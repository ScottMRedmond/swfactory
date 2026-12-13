# Deploying the orchestrator

How to set up the orchestrator on the factory PC, release a new version, and recover. The design is in [orchestrator.md](orchestrator.md) (where it runs and [Deploying](orchestrator.md#deploying)), and why it's on this PC is in [ADR 0002](adr/0002-orchestrator-on-a-linux-mini-pc.md).

**Steps 0–8 and the local [backups](#backups) were run on the PC on 2026-12-13**, on Ubuntu 26.04; the off-machine backup hasn't been yet. Steps still marked *untested* are the ones most likely to need fixing.

The orchestrator is one process (`factory serve`) and one SQLite file. systemd runs it as the `swfactory` user, from `orchestrator/deploy/factory-orchestrator.service`. The same PC is the development machine, under your development account, `<you>`, and is administered as a separate `admin` account. [Steps 0–2](#0-the-pc) set up the three accounts and keep them apart.

| What | Where |
|---|---|
| Code | `/home/swfactory/swfactory`, checked out at a release tag |
| `factory` command | `/home/swfactory/swfactory/orchestrator/.venv/bin/factory` |
| Database | `/home/swfactory/.factory/factory.db` |
| Bare repos for checking and pushing bundles | `/home/swfactory/.factory/git/` |
| Orchestrator log (JSON lines, rotated, 30 days) | `/home/swfactory/.factory/logs/` |
| stdout and stderr (crashes before logging starts) | the journal: `sudo journalctl -u factory-orchestrator` |
| Nightly database backups (the newest 14) | `/home/swfactory/.factory/backups/`, and optionally off the machine with restic |
| The App's id and key path | `/home/swfactory/.factory/orchestrator.env` |
| GitHub App private key | `/home/swfactory/.factory/app-key.pem` |

## One-time setup

### 0. The PC

1. In the BIOS, so it comes back after a power cut with nothing attached. The names vary by maker:
   - The power-loss setting (**After Power Loss**, **AC Recovery** or similar): **Power On**.
   - Anything that stops at boot for a missing keyboard or a warning, waiting for F1: turn it off (on a Dell, under **POST Behavior**, **Keyboard Errors** off and **Continue on Warnings and Errors**).

   Some keyboards (wireless, or with n-key rollover) don't work early enough to press the BIOS key at power-on. From Ubuntu, `sudo systemctl reboot --firmware-setup` gets there instead.
2. Install **Ubuntu Server LTS** (24.04 or newer) over Ethernet. Call the machine `factory-pc`, name the installer's account `admin`, and tick **Install OpenSSH server**. `admin` is the only account that can use `sudo`, and you never develop or run agents as it (see [step 2](#2-your-development-account)). Ubuntu Server doesn't sleep and installs security updates by itself (`unattended-upgrades`).
3. Let it reboot by itself when an update needs one, such as a new kernel. Otherwise the update is installed but not running until someone reboots. As `admin`, write `/etc/apt/apt.conf.d/52factory-upgrades`:

   ```
   Unattended-Upgrade::Automatic-Reboot "true";
   Unattended-Upgrade::Automatic-Reboot-Time "04:30";
   ```

   04:30 is after the 03:30 [backup](#backups). The orchestrator comes back by itself after a reboot ([step 7](#7-the-systemd-service)), and runs in flight keep going on Actions. An SSH session left open doesn't stop the reboot. Check:

   ```sh
   cat /etc/apt/apt.conf.d/20auto-upgrades           # Update-Package-Lists and Unattended-Upgrade both "1"
                                                     # (if not: sudo dpkg-reconfigure -plow unattended-upgrades)
   apt-config dump | grep -i automatic-reboot        # both settings above
   sudo unattended-upgrade --dry-run --debug 2>&1 | tail   # ends "upgrade result: True"
   systemctl list-timers apt-daily-upgrade.timer     # a next run, around 06:00
   ```

   The upgrade runs each morning, and if it leaves a reboot pending, the reboot waits until the next 04:30. So after a kernel update (*untested*), check that `/var/run/reboot-required` doesn't stay around for more than a day, and `last reboot | head` shows the reboot.
4. To run it on Wi-Fi, keeping Ethernet as an optional extra: Ubuntu Server needs `wpasupplicant` for Wi-Fi, and an install over Ethernet doesn't include it, so with the cable still in, `sudo apt install wpasupplicant`. Then, as `admin`, edit the netplan file (`sudoedit /etc/netplan/*.yaml`). Find the interface names with `ip -br link`: Wi-Fi ones start `wl`, Ethernet ones `en`.

   ```yaml
   network:
     version: 2
     ethernets:
       <ethernet interface>:
         optional: true
         dhcp4: true
     wifis:
       <Wi-Fi interface>:
         dhcp4: true
         access-points:
           "<network name>":
             password: "<Wi-Fi password>"
   ```

   - `optional: true` on Ethernet stops boot waiting up to 2 minutes (in `systemd-networkd-wait-online`) for a cable that isn't plugged in. Wi-Fi stays required.
   - If the file was written on other hardware, delete any `match: macaddress:` and `set-name:` lines, or `netplan apply` fails with "Cannot find unique matching interface".
   - The file holds the Wi-Fi password, so `sudo chmod 600 /etc/netplan/*.yaml`. Then `sudo netplan generate` (prints nothing if the file is valid) and `sudo netplan apply`, and check with `ip -br addr`.

   When both are connected, Ethernet is preferred (route metric 100, against 600 for Wi-Fi).
5. Give the laptop the name in `~/.ssh/config`. If the PC answers on the home network as `<hostname>.local` (mDNS), use that as `HostName`, so its IP can change and no DHCP reservation is needed (if the name doesn't resolve, `sudo apt install avahi-daemon`). Otherwise reserve its IP address in the router's DHCP settings and use the IP. `User` is your development account, `<you>`, which you'll add in step 1, so plain `ssh factory-pc` and VS Code Remote-SSH use it. `AddressFamily inet` keeps SSH on IPv4: a `.local` name can also resolve to an IPv6 address, and the firewall's SSH rule ([step 1](#1-the-accounts-and-ssh)) only lets in IPv4:

   ```
   Host factory-pc
       HostName <hostname>.local
       AddressFamily inet
       User <you>
       ForwardAgent no
   ```

6. Check from the laptop: `ssh admin@factory-pc hostname` prints `factory-pc`. Then, with no keyboard, mouse or monitor attached (and the Ethernet cable out, if it runs on Wi-Fi), pull the PC's power cable, plug it back in without pressing the power button, and check it answers `ssh admin@factory-pc true` again once it has booted. On Wi-Fi, allow a minute or two for it to connect and the name to resolve.

### 1. The accounts and SSH

As `admin` on the PC:

1. Add the `swfactory` user and `<you>`. Neither has a password, so they can only be reached with an SSH key, and neither is in the `sudo` group:

   ```sh
   sudo adduser --disabled-password --gecos "" swfactory
   sudo adduser --disabled-password --gecos "" <you>
   sudo chmod 700 /home/*
   ```

   Ubuntu makes new homes readable by their own group only, but `700` makes sure. Run the `chmod` again for any user you add later.
2. From the laptop, put your public key on all three accounts and check they get in:

   ```sh
   ssh-copy-id admin@factory-pc               # with admin's password
   ssh -t admin@factory-pc 'for u in swfactory <you>; do
     sudo install -d -m 700 -o $u -g $u /home/$u/.ssh &&
     sudo install -m 600 -o $u -g $u ~/.ssh/authorized_keys /home/$u/.ssh/; done'
   ssh swfactory@factory-pc true
   ssh factory-pc true
   ```

3. Turn off password login for SSH. Add to `/etc/ssh/sshd_config.d/01-local.conf`, then `sudo systemctl restart ssh`:

   ```
   PasswordAuthentication no
   KbdInteractiveAuthentication no
   ```

   sshd keeps the first value it reads for each setting, and reads the drop-ins in name order. Ubuntu's installer can write `PasswordAuthentication yes` to `50-cloud-init.conf`, so the file's name must sort before it: `100-factory.conf` sorts after it and is ignored. Check: `sudo sshd -T | grep -iE 'passwordauthentication|kbdinteractive'` prints `no` for both.

4. Turn on the firewall, letting in only SSH from the home network. Allow SSH **before** enabling it, or the session you're in is cut off. `<home subnet>` is the network the router hands out, such as `192.168.1.0/24`:

   ```sh
   sudo ufw default deny incoming
   sudo ufw default allow outgoing
   sudo ufw allow from <home subnet> to any port 22 proto tcp
   sudo ufw enable
   ```

   Ubuntu's default ufw rules already let mDNS through, so `<hostname>.local` keeps resolving; check that `ssh factory-pc true` still works from the laptop.

   Nothing else on the PC needs to be reached from outside: the orchestrator only makes outgoing calls to GitHub, and dev servers are reached through VS Code's port forwarding, which runs over SSH.
5. Check from the laptop that the key gets in, a password is refused, the homes are closed, and the firewall is on:

   ```sh
   ssh swfactory@factory-pc true                          # succeeds
   ssh -o PubkeyAuthentication=no swfactory@factory-pc    # must fail with "Permission denied (publickey)"
   ssh factory-pc ls /home/swfactory                      # must fail with "Permission denied"
   ssh factory-pc ls /home/admin                          # must fail with "Permission denied"
   ssh -t admin@factory-pc sudo ufw status                # "Status: active", and only the port 22 rule
   ```

#### Access from away (optional)

Without this, SSH works on the home network only. [Tailscale](https://tailscale.com) adds access from anywhere, with no port forwarding on the router: it only makes outgoing connections.

1. As `admin`, install it and sign the PC in, opening the printed URL on the laptop:

   ```sh
   curl -fsSL https://tailscale.com/install.sh | sh
   sudo tailscale up
   ```

   Leave out two flags. Don't use `--ssh`: keep OpenSSH and its keys, so the key-only login and the checks above still hold. Don't set `--operator=<you>`: it would let anything running as you change the PC's Tailscale settings.
2. In the admin console (login.tailscale.com/admin/machines), pick **Disable key expiry** in the PC's `…` menu. Otherwise it drops off the tailnet after about 180 days, and logging it back in needs you at home.
3. Let SSH in over Tailscale. Only devices signed into your tailnet can reach `tailscale0`, so "Anywhere" in `ufw status` means your own devices; ufw adds a v6 copy of the rule by itself:

   ```sh
   sudo ufw allow in on tailscale0 to any port 22 proto tcp
   ```

4. Install Tailscale on the laptop and sign in with the same account. On macOS the app doesn't put `tailscale` on the `PATH`; the standalone app's settings have **Install CLI**, or alias `tailscale` to `/Applications/Tailscale.app/Contents/MacOS/Tailscale`. Spell `MacOS` exactly: the app crashes ("bundleIdentifier is unknown") when started through a path in different case.
5. Add a second host to the laptop's `~/.ssh/config`. `<tailnet>` is the MagicDNS suffix, under **DNS** in the admin console or `MagicDNSSuffix` in `tailscale status --json`. Keep `factory-pc` on `<hostname>.local` for home: that name doesn't resolve away from home, and `ssh` just hangs.

   ```
   Host factory-pc-ts
       HostName factory-pc.<tailnet>.ts.net
       AddressFamily inet
       User <you>
       ForwardAgent no
   ```

6. Check from away, such as on a phone's hotspot: `tailscale ping factory-pc` gets a pong, and `ssh factory-pc-ts true` succeeds.

### 2. Your development account

You develop on this PC as `<you>`, often with an agent working as you. Treat anything running as you as something that may be turned against you, for example by a prompt injection in an issue, a web page or a dependency. It can change any file you own, so it must have no way to become root or `swfactory`, and no way back to the laptop.

**No sudo, not even with a password.** An agent working as you could edit your `~/.bashrc` to catch your password the next time you typed `sudo`. So `<you>` isn't in the `sudo` group, and admin work is done as `admin`:

- Reach `admin` only with a fresh `ssh admin@factory-pc` from the laptop, never with `su` or `ssh` from a shell of yours, which could be tampered with.
- Reach `admin` from a terminal only, never with VS Code Remote-SSH. VS Code installs its server and your extensions in the account it connects to, so as `admin` every extension would run with `admin`'s sudo.
- As `admin`, never run anything from your home: no scripts, checkouts or unit files from `/home/<you>`. This runbook only ever copies from `/home/swfactory/swfactory`, which is a release tag.
- Every `sudo` on the PC is run as `admin`, except `swfactory`'s one restart rule ([step 8](#8-let-swfactory-restart-its-own-service)).

Check, as `admin`:

```sh
sudo -l -U <you>                                      # "User <you> is not allowed to run sudo"
sudo grep -rs NOPASSWD /etc/sudoers /etc/sudoers.d      # only the swfactory rule from step 8, once it exists
```

**No `docker` group, and no root Docker daemon.** A container started through the system daemon can mount `/home/swfactory`. Use **rootless Docker** instead, which runs a daemon as you, with only your rights. As `admin`, check that `grep <you> /etc/subuid /etc/subgid` shows a line in each (`adduser` adds them), then install Docker Engine from Docker's apt repository, as in docs.docker.com → Install → Ubuntu (Docker publishes it for each Ubuntu release, 26.04 included):

```sh
# as admin
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
sudo tee /etc/apt/sources.list.d/docker.sources >/dev/null <<SRC
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
SRC
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-ce-rootless-extras uidmap

sudo systemctl disable --now docker.service docker.socket containerd.service   # no root daemons
sudo rm -f /var/run/docker.sock
sudo loginctl enable-linger <you>                        # keep your daemon running when you're logged out
```

The install enables the root `containerd` as well as Docker. Rootless Docker starts its own containerd as you, so nothing needs the root one.

Then, as `<you>`, in a fresh `ssh` login rather than `su`, since the user daemon needs a real login session:

```sh
dockerd-rootless-setuptool.sh install                     # also enables the service, to start at boot
docker context use rootless
```

The tool suggests setting `PATH` and `DOCKER_HOST`; neither is needed, since `/usr/bin` is already on the path and the `rootless` context points at your socket. Its log warns of no `io.max` support: a rootless daemon can't limit containers' disk I/O, which doesn't matter here. On Ubuntu 24.04 and newer, AppArmor restricts the user namespaces rootless Docker needs; the packaged install worked on 26.04 without changes, but if the tool stops with an AppArmor message, follow the one it prints.

Check, as `admin`:

```sh
systemctl is-enabled docker.service docker.socket containerd.service   # all "disabled"
ls /var/run/docker.sock /run/containerd/containerd.sock                # neither exists
getent group docker                                                    # no members after the last ":"
loginctl show-user <you> -p Linger                                     # Linger=yes
```

And as `<you>`:

```sh
docker run --rm hello-world
docker run --rm -v /home/<admin's or swfactory's home>:/h alpine ls /h     # must fail with "Permission denied"
```

`unattended-upgrades` only updates packages from Ubuntu's own archive, so it leaves Docker alone. To have Docker's security fixes installed the same way, as `admin`:

```sh
echo 'Unattended-Upgrade::Origins-Pattern { "origin=Docker"; };' | sudo tee -a /etc/apt/apt.conf.d/52factory-upgrades
```

Check: `sudo unattended-upgrade --dry-run --debug 2>&1 | grep -i 'allowed origins'` ends with `origin=Docker`, and `apt-cache policy | grep -A1 download.docker.com` shows `release o=Docker,…`, so the pattern matches Docker's packages.

**A container that writes to a folder of yours should run as root inside it.** In rootless Docker, root in a container is `<you>` on the host, with no more rights than you have. Any other container user maps to one of your subordinate UIDs, such as 100999. Files that user writes to a bind-mounted folder (`docker run -v`) belong to that UID on the host, and `<you>` can't edit or delete them. If an image runs as another user, add `--user root`. Check, as `<you>`: `ls -ln` on the folder shows only your own UID.

**Nothing on the PC can reach back into the laptop.** An SSH connection doesn't let the PC in unless something is forwarded, so on the laptop (*untested*: check the settings' names when you get there):

- Keep `ForwardAgent no` for `factory-pc` ([step 0](#0-the-pc)), and in VS Code's settings set `"remote.SSH.enableAgentForwarding": false`. With forwarding on, anything running as you on the PC can use your laptop's SSH keys while you're connected.
- Don't use `ssh -R` (remote forwarding) or `-X` (X11) to the PC.
- In System Settings → General → Sharing, turn off **Remote Login**, and **File Sharing** if you don't use it, and turn on the firewall (System Settings → Network → Firewall). The PC is on the same home network, so any service the laptop offers is open to it.

One path remains: VS Code itself. Its server runs on the PC, and VS Code warns that a compromised remote can use the connection to run code on your local machine. Keep VS Code updated.

**Agents run straight on the PC as `<you>`, with no dev container.** The accounts above are the boundary: an agent can't become root or `swfactory`, read the App key, or reach the laptop. A container would only protect `<you>`'s own files, such as your shell startup files, other checkouts and VS Code's settings and extensions on the PC, and this runbook already treats all of those as possibly tampered with. So keep nothing in `<you>` worth more than the code and the limited token below.

**Install development tools as `<you>`, without sudo.** Use installers that work in your home: [uv](https://docs.astral.sh/uv/) for Python, [mise](https://mise.jdx.dev/) or nvm for Node, and Claude Code's native installer. Use `apt install` as `admin` only for what has no user-level installer, from Ubuntu's archive, never from a script in your home.

**Limit what your credentials can reach.** An agent can use any GitHub credentials `<you>` has. So the token you give `gh auth login` (or Git's credential helper) as `<you>` should be a fine-grained token limited to the repos you develop. Check, as `<you>`: `gh auth status` shows that token. Releases are deployed from tags by hand, so nothing an agent pushes reaches the orchestrator without you.

Never put the App key, the production database or `swfactory`'s Claude login in `<you>`. To try the orchestrator while developing, use a separate test App and database.

### 3. Tools

As `admin`: `sudo apt install git python3 python3-venv restic`. Python 3.12 or newer is required: check `python3 --version`.

### 4. The code

As `swfactory`:

```sh
git clone https://github.com/ScottMRedmond/swfactory.git ~/swfactory
cd ~/swfactory
git checkout <release tag>
python3 -m venv orchestrator/.venv
orchestrator/.venv/bin/pip install ./orchestrator
install -d -m 700 ~/.factory
```

Put `~/swfactory/orchestrator/.venv/bin` and `~/.local/bin` on `swfactory`'s `PATH` at the **top** of `~/.bashrc`, so `ssh swfactory@factory-pc factory status` works. It has to go at the top: bash reads `~/.bashrc` for `ssh` with a command, but Ubuntu's `~/.bashrc` stops early for a non-interactive shell.

```sh
sed -i '1i export PATH="$HOME/swfactory/orchestrator/.venv/bin:$HOME/.local/bin:$PATH"' ~/.bashrc
```

### 5. The GitHub App key

Give the PC a key of its own. On github.com: profile picture → **Settings** → **Developer settings** (bottom of the sidebar) → **GitHub Apps** → **Edit** next to the App, then **Credentials → Key pairs** in the sidebar, and generate a private key there. (Not **Settings → Applications → Installed GitHub Apps**: that's where the App is installed, not its keys.) A GitHub App can have several, so this one is only ever used here, and can be revoked on its own if the PC is lost, without touching any other key. Delete any key nothing uses any more, such as an old machine's. Copy it to the PC, then delete the downloaded copy from your laptop. The key must exist **only** here.

```sh
scp app.private-key.pem swfactory@factory-pc:.factory/app-key.pem
ssh swfactory@factory-pc chmod 600 .factory/app-key.pem
```

Then, as `swfactory`, write the App's id (on the App's settings page) and the key's path where both the service and `factory doctor` read them. Neither is secret:

```sh
printf 'FACTORY_APP_ID=<app id>\nFACTORY_APP_KEY_FILE=/home/swfactory/.factory/app-key.pem\n' > ~/.factory/orchestrator.env
chmod 600 ~/.factory/orchestrator.env
sed -i '2i set -a; . ~/.factory/orchestrator.env; set +a' ~/.bashrc
```

`~/.factory` is mode 700, so only `swfactory` (and root) can read the key, the database and its backups. Check as `<you>`:

```sh
ls /home/swfactory/.factory    # must fail with "Permission denied"
```

### 6. Claude Code, for reading usage

The orchestrator runs `claude -p /usage` before dispatching, to apply the [usage pause](orchestrator.md#limits-and-brakes). It never runs a model on the PC. As `swfactory`:

1. Install Claude Code with the native installer (`curl -fsSL https://claude.ai/install.sh | bash`), which puts `claude` in `~/.local/bin`. The unit's `PATH` includes it, and so does `~/.bashrc` from [step 4](#4-the-code): if the installer warns it isn't on your `PATH`, ignore its suggested fix and run `source ~/.bashrc`, since the shell you're in started before step 4 changed it.
2. Run a full `claude auth login`. Over SSH it prints a URL: open it on the laptop and paste the code back. A `setup-token` token isn't enough: `/usage` then returns no usage report, and the factory never dispatches.
3. Check that the orchestrator's own code reads it: `~/swfactory/orchestrator/.venv/bin/python -c 'from factory import usage; print(usage.read_claude())'` prints the limits (`session`, `weekly_all`, …, each with `percent` and `resets_at`), not `no usage_report`.

**From systemd: *untested*.** On the Mac mini, a launchd job got a full `usage_report` from a login made over SSH. On Linux, Claude Code keeps its login in a file under `~/.claude` instead of a keychain, so a service should see it too. After step 7, `factory status` should show a fresh usage reading.

**The login expires.** The usage result carries `credential_expires_at`, about 30 days after `claude auth login`. Whether Claude Code renews it by itself without anyone running it interactively hasn't been checked. If it lapses, usage becomes unreadable, the factory stops dispatching, and after 15 minutes it opens a [factory problem](orchestrator.md#observability). The fix is to run `claude auth login` again as `swfactory`.

### 7. The systemd service

Start it paused, so it can't act on a leftover trigger label before you've seen which repos it finds. The CLI never creates the database (only `factory serve` does), so as `swfactory`, create it with the same code, then pause:

```sh
~/swfactory/orchestrator/.venv/bin/python -c 'from factory import db; db.connect("/home/swfactory/.factory/factory.db").close()'
factory pause
```

(When moving from another machine, skip this: the copied database is already paused.)

Then as `admin`. The unit file needs no editing: it reads the App's id and key path from `orchestrator.env`.

```sh
sudo cp /home/swfactory/swfactory/orchestrator/deploy/factory-orchestrator.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now factory-orchestrator
```

`enable` starts it at boot, and `Restart=always` restarts it 30 seconds after it exits.

Check it's running:

```sh
systemctl status factory-orchestrator     # active (running), and its pid
factory status                            # as swfactory: last poll per repo, usage reading
factory logs --follow                     # as swfactory
```

If it won't stay up, look in `sudo journalctl -u factory-orchestrator -n 50` first.

Check it comes back by itself, once after a crash and once after a reboot:

```sh
sudo kill $(systemctl show -p MainPID --value factory-orchestrator)
sleep 35; systemctl status factory-orchestrator        # a new pid
sudo reboot                                            # then, without logging in:
ssh swfactory@factory-pc 'factory status | head -3; factory logs | tail -3'
```

On Wi-Fi, the first poll after a reboot can fail with "Temporary failure in name resolution": the service starts before DNS works. Polling retries by itself, and so does a failed usage reading, every 5 minutes.

Before `factory resume`, check that `factory status` lists the repos you expect as `enrolled`, and that none of them has an open issue or PR carrying a trigger label you don't want acted on (`agent:explore`, `agent:implement`, `agent:implement-spec`, `agent:review`).

### 8. Let `swfactory` restart its own service

`swfactory` isn't an admin. One sudo rule lets it restart the orchestrator, and nothing else, so releases don't need `admin`. As `admin`:

```sh
sudo visudo -f /etc/sudoers.d/factory
```

Add this one line and save (`visudo` refuses a rule with a syntax error):

```
swfactory ALL=(root) NOPASSWD: /usr/bin/systemctl restart factory-orchestrator.service
```

Check from the laptop. It prints the command back if it's allowed, without running it:

```sh
ssh swfactory@factory-pc 'sudo -n -l /usr/bin/systemctl restart factory-orchestrator.service'   # prints the command back
ssh swfactory@factory-pc 'sudo -n /usr/bin/systemctl stop factory-orchestrator.service'          # must fail
sudo grep -rs NOPASSWD /etc/sudoers /etc/sudoers.d                                                 # as admin: only this rule
```

Ubuntu 26.04's sudo is `sudo-rs`: it refuses with "I'm sorry swfactory. I'm afraid I can't do that" rather than "a password is required", and `visudo -c` names only `/etc/sudoers`, though the files in `sudoers.d` are read.

sudo matches the arguments exactly, so the restart must be written exactly as in the rule, `.service` included. Anything else asks for a password and fails.

### 9. Enrol a repo

For each repo: install the GitHub App on it, add its `.factory/` enrolment and caller workflow on its default branch (see [Enrolling a repo](software-factory.md#enrolling-a-repo)), add the `CLAUDE_CODE_OAUTH_TOKEN` secret, then:

```sh
factory doctor <owner>/<repo>
```

It checks what the orchestrator can see and dispatches a `smoke` run, which uses no Claude usage.

## Releasing a new version

Deploy by hand, from a tag, never automatically from `main`.

1. Merge to `main`. If the change touched `contracts/`, the order matters: **merge first, then redeploy** (see [The runner contract](software-factory.md#the-runner-contract)). Callers already use `run.yml@main`, which accepts the current and the previous `contract_version`.
2. Tag it: `git tag v<N> && git push origin v<N>`.
3. On the PC, as `swfactory`:

   ```sh
   cd ~/swfactory
   git fetch --tags
   git checkout v<N>
   orchestrator/.venv/bin/pip install ./orchestrator   # picks up new dependencies
   sudo /usr/bin/systemctl restart factory-orchestrator.service
   ```

   The [sudo rule](#8-let-swfactory-restart-its-own-service) allows this one command without a password. Installing, enabling or stopping the service still needs `admin`.
4. Check `factory status` and `factory logs` for the startup lines and the first poll.

Runs in flight keep going on Actions during the restart. The orchestrator collects them when it comes back.

If a unit file itself changed, copy it again as in step 7 (or [Backups](#backups) for the backup units), then, as `admin`:

```sh
sudo systemctl daemon-reload
sudo systemctl restart factory-orchestrator
```

## Rolling back

- **Code:** `git checkout v<N-1>`, reinstall, restart.
- **A bad migration:** before migrating, the orchestrator copies the database to `factory.db.before-v<N>`. Stop the service, put the copy back, and check out the previous tag. Stopping and starting the service needs `admin`; the copy must be made as `swfactory`, so the file stays its own:

  ```sh
  # as admin
  sudo systemctl stop factory-orchestrator
  # as swfactory
  cp ~/.factory/factory.db.before-v<N> ~/.factory/factory.db
  rm -f ~/.factory/factory.db-wal ~/.factory/factory.db-shm
  cd ~/swfactory && git checkout v<N-1> && orchestrator/.venv/bin/pip install ./orchestrator
  # as admin
  sudo systemctl start factory-orchestrator
  ```

  Runs recorded after the migration are lost from history. Their work isn't: it's on GitHub.

## Stopping it

- To stop new work but keep collecting what's in flight: `factory pause`, then `factory resume`.
- To stop the process, as `admin`: `sudo systemctl stop factory-orchestrator`, and `sudo systemctl disable factory-orchestrator` too if it should stay stopped after a reboot. Runs in flight keep going on Actions, and their files wait there (for 7 days) until it's back.

## Backups

`factory backup` copies the database to `backups/factory-<date>.db` beside it (`~/.factory/backups/`) with SQLite's online backup, which is safe while the orchestrator runs, and deletes all but the newest 14 copies. It runs in `factory-backup.service`, started nightly at 03:30 by `factory-backup.timer`. If the PC was off at 03:30, the timer runs it as soon as the PC is back.

The local copies cover a corrupted database or a bad migration, not a dead drive. For that, restic can also copy them off the machine, encrypted ([below](#off-the-machine-optional)). Losing the database loses history, attempt counts and workflow rows, not work (see [State](orchestrator.md#state)), so the off-machine copy is optional. It matters most once real repos are enrolled and long spec builds are in flight.

Install the units, as `admin`:

```sh
sudo cp /home/swfactory/swfactory/orchestrator/deploy/factory-backup{.service,.timer,-offsite.service} /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now factory-backup.timer
sudo systemctl start factory-backup.service     # one backup now, to check it
sudo ls /home/swfactory/.factory/backups/        # today's copy
systemctl status factory-backup-offsite         # "start condition unmet" until restic is set up
systemctl list-timers factory-backup.timer      # the next run
```

`/home/swfactory` is closed to `admin`, so give full paths with `sudo` as above, rather than `cd` there. For the same reason, `systemd-analyze verify` run as `admin` reports `factory` as "not executable"; the real run, as `swfactory`, isn't affected.

If a night's backup is missing, `systemctl status factory-backup` shows whether it failed, and `sudo journalctl -u factory-backup` shows why. A missing or unreadable database fails the backup and leaves the old copies alone.

### Off the machine (optional)

When `factory-backup.service` succeeds, it starts `factory-backup-offsite.service`, which runs restic, keeping 30 daily snapshots. That unit is skipped unless `/home/swfactory/.factory/restic.env` exists, so turning it on needs no unit changes. Without it, `systemctl status factory-backup-offsite` says the condition wasn't met, which is expected.

*Untested.* Choose where the copies go: any restic repository works, such as a NAS over SFTP or a cloud bucket (Backblaze B2, S3). For B2, make a private bucket and an application key limited to that bucket, read and write, with **Allow List All Bucket Names** off. As `swfactory`, write its settings and a password, then create the repository:

```sh
openssl rand -base64 32 > ~/.factory/restic-password
cat > ~/.factory/restic.env <<'END'
# e.g. s3:https://s3.us-west-000.backblazeb2.com/BUCKET/factory
RESTIC_REPOSITORY=<repository>
RESTIC_PASSWORD_FILE=/home/swfactory/.factory/restic-password
# The storage's credentials, e.g. AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY
END
chmod 600 ~/.factory/restic-password ~/.factory/restic.env
(set -a; . ~/.factory/restic.env; restic init)
```

systemd reads this file too, and unlike a shell it keeps a comment that follows a value as part of the value, so put comments on lines of their own.

**Keep a copy of the restic password and the storage's credentials off the PC too**, in a password manager. Without them the off-machine copies can't be read, and the PC dying is the case they're for.

Check, as `admin`: `sudo systemctl start factory-backup.service`, then `systemctl status factory-backup-offsite` shows it ran and succeeded, and as `swfactory`, `(set -a; . ~/.factory/restic.env; restic snapshots)` shows a snapshot.

### Restoring

Follow the bad-migration steps in [Rolling back](#rolling-back), copying `~/.factory/backups/factory-<date>.db` instead of `factory.db.before-v<N>`, and skipping the checkout. If the local copies are gone too and restic is set up, first get them back from it, as `swfactory`:

```sh
(set -a; . ~/.factory/restic.env; restic restore latest --target /tmp/restore)
ls /tmp/restore/home/swfactory/.factory/backups/     # copy one from here, then rm -rf /tmp/restore
```

If `factory.db` is lost while the service runs, the orchestrator starts a new, empty one, and each night's copy of it pushes out a good one. Restore within two weeks from the local copies, or within 30 days from restic.

The App key can be regenerated from the App's settings page if it's lost; revoke the old one there too.

## Moving to another machine

Stop the service, then copy `factory.db` (or last night's backup) to the new machine and follow the one-time setup there, generating the new machine its own App key (step 5). Revoke the old machine's key on the App's settings page once the new one is running. Nothing else is stateful: `git/` is rebuilt as needed and logs are just history.

**Never run two orchestrators at once.** Both would act on the same labels, and push, comment and dispatch twice. Stop the old one before starting the new one.

### Taking it off the Mac mini (once)

*Untested:* these steps haven't been run yet.

The orchestrator first ran on the family Mac mini, under launchd, as `SWFactory`. This takes it off and keeps its database for the PC. It doesn't need the PC's service to be running: until it starts, nothing reacts to trigger labels, and they wait on GitHub. But if the Mac mini's App key is the App's only one, step 5 needs the PC's key first (its [step 5](#5-the-github-app-key)).

1. **Let runs in flight finish.** As `SWFactory`: `factory pause`, then wait until `factory status` shows no runs in flight. Pausing stops dispatching but keeps collecting. A run still in flight when the orchestrator stops is only collected if the database reaches the PC within 7 days, while the runner keeps its files.
2. **Stop the jobs and remove them, so nothing starts at boot.** Do this before copying the database: a paused orchestrator still polls, so a trigger it picked up after the copy was made would be lost. As an admin on the Mac mini:

   ```sh
   sudo launchctl bootout system/local.factory.orchestrator
   sudo launchctl bootout system/local.factory.backup
   sudo rm /Library/LaunchDaemons/local.factory.orchestrator.plist /Library/LaunchDaemons/local.factory.backup.plist
   sudo rm /etc/sudoers.d/factory
   ```

   `bootout` stops a job now; removing its plist is what stops it starting at the next boot. Check:

   ```sh
   sudo launchctl print system/local.factory.orchestrator   # "Could not find service"
   sudo launchctl print system/local.factory.backup         # "Could not find service"
   ls /Library/LaunchDaemons | grep factory                  # nothing
   sudo visudo -c                                            # every file parsed OK
   ```

   If System Settings → General → Login Items & Extensions listed the factory's jobs under **Allow in the Background**, they're gone from there too. Restart the Mac mini and run the `launchctl print` checks again to be sure.
3. **Keep the database.** As `SWFactory`: `factory backup`. Then from the laptop:

   ```sh
   scp SWFactory@macmini:.factory/backups/factory-<date>.db ~/factory-handover.db
   chmod 600 ~/factory-handover.db
   ```

   It holds rendered tickets from private repos, so keep it private, and delete it once the PC is running. It's also paused, which step 1 stored in it.
4. **Sign out Claude Code.** As `SWFactory`: `claude auth logout`.
5. **Revoke the Mac mini's App key.** Nothing uses it once the job is gone. First get its fingerprint, as `SWFactory` (the key file is still there until step 6):

   ```sh
   openssl rsa -in ~/.factory/app-key.pem -pubout -outform DER | openssl sha256 -binary | openssl base64
   ```

   Then on github.com: profile picture → **Settings** → **Developer settings** (bottom of the sidebar) → **GitHub Apps** → **Edit** next to the App. In the sidebar, **Credentials → Key pairs** lists each key's SHA256 fingerprint: delete the one that matches. (Not **Settings → Applications → Installed GitHub Apps**: that's where the App is installed, not its keys.)

   GitHub won't delete an App's only key. If the Mac mini's is the only one, do the PC's [step 5](#5-the-github-app-key) first, then come back to this.
6. **Delete the `SWFactory` user.** End any SSH sessions as `SWFactory` first. Then System Settings → Users & Groups → ⓘ next to `SWFactory` → **Delete User**, choosing **Delete the home folder**. That removes the key file, the database, its backups and the Claude login. Check: `id SWFactory` says there's no such user, and `/Users/SWFactory` is gone.
7. **Tidy up, if you want:**
   - Turn off **Remote Login** in Sharing if nothing else uses it.
   - `brew uninstall python@3.12` if nothing else uses it.
   - Leave the other family home folders at mode 700: it's harmless and keeps them private.
   - Time Machine still holds old copies of `SWFactory`'s home, App key included. The key is revoked, so they're harmless; delete those backups if you'd rather not keep them.
   - Remove the `macmini` entry from the laptop's `~/.ssh/config` if only the factory used it.

**Then, on the PC:** do steps 0–6, copy the database across, and delete the laptop's copy:

```sh
scp ~/factory-handover.db swfactory@factory-pc:.factory/factory.db
rm ~/factory-handover.db
```

Then do steps 7–8, run `factory resume` as `swfactory`, set up [Backups](#backups), and check `factory status` shows the history and a fresh poll.
