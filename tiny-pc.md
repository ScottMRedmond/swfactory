# Lenovo ThinkCentre M80q (renewed): setup notes

Session date: 2026-11-28

## Status

- **Hardware checked:** chassis, ports, SSD, both RAM slots, Windows 11 activation.
- **Problem found:** one RAM stick (unbranded) is defective. The seller has been contacted and promised a replacement stick (2026-12-05).
- **Current setup:** running on the good stick only (16GB, single-channel).
- **Plan:** test in Windows 11 → update the BIOS and firmware → install Ubuntu Server LTS on a new 1 TB NVMe SSD, leaving the original SATA SSD (with Windows) untouched.
- **Fallback:** if the replacement RAM doesn't work, return the PC with its original SATA SSD and keep the NVMe SSD for a later upgrade.

## Installing Ubuntu on the NVMe SSD

The SATA SSD must stay exactly as it came, so the PC can be returned with it.

1. **Do the Windows steps first** (SSD health check, stress test, BIOS and ME firmware update), while Windows is still the easy default.
2. **Install the NVMe SSD** in the M.2 slot. Peel any film off the thermal pad.
3. **Take the SATA SSD out during the install.** Ubuntu's installer reuses an existing EFI system partition, so with the SATA drive present it can put Ubuntu's boot files on the Windows drive. Ubuntu would then fail to boot without that drive, and the drive would no longer be as it came. With only the NVMe SSD present, the installer also can't wipe the wrong disk.
4. Install Ubuntu Server LTS on the NVMe SSD, following `docs/deploying.md`.
5. **Put the SATA SSD back** and set the BIOS boot order to the NVMe SSD first. Windows stays reachable from the F12 boot menu. Don't format or mount the SATA SSD from Ubuntu until the return decision is made.

## Hardware as received

| Component | Details |
|---|---|
| Storage | Kingfast F10 512GB 2.5" SATA SSD, a budget drive the refurbisher probably added. Passed Lenovo Diagnostics. |
| M.2 slot | Empty. Has a blue tool-less retention clip and purple thermal pads (peel any film before installing a drive). |
| RAM stick A | Samsung M471A2K43DB1-CWE, 16GB DDR4-3200 SO-DIMM, original Lenovo part. **Passes in both slots.** |
| RAM stick B | Unbranded, probably 16GB. **Defective.** |
| Graphics | Intel integrated graphics (supports Quick Sync). No PCIe slot. |
| Windows 11 | Activated. The license is stored in the firmware, so reinstalling later is free. |

## RAM diagnosis

1. The extended Lenovo Diagnostics run (estimated 3h20m) failed several memory tests: Quick Random Pattern, Advanced Integrity, Walking Ones Left/Right. Each failure said "Critical: There was a problem with the memory address… expected value X, read Y."
2. Stick A alone, slot 1: **passed**.
3. Stick B alone, same slot: **failed** (Quick Random Pattern).
4. Stick A alone, slot 2: **passed**.

**Conclusion:** stick B is bad. Both slots and the motherboard work.

Photos of the errors were taken. The failure code (if any) is in the Results/History section of Lenovo Diagnostics.

## Seller claim (500-character form version)

> Renewed M80q (serial ______) has a defective RAM stick. Lenovo Diagnostics showed critical memory errors. Tested each stick alone: original Samsung 16GB DDR4-3200 (M471A2K43DB1-CWE) passes in both slots; the unbranded second stick fails (Random Pattern, Walking Ones, Advanced Integrity). Please send a matching 16GB DDR4-3200 SO-DIMM, or a partial refund to cover one. Photos available.

To do: fill in the serial, attach photos if the form allows it, and send.

## Replacement RAM cost (Canada, late Nov 2026)

- New 16GB DDR4-3200 SO-DIMM, in stock at major retailers (Best Buy, Newegg, Amazon.ca): **about C$160–190**. Memory prices are high right now.
- Cheaper used options: search eBay.ca, Kijiji or Marketplace for **M471A2K43DB1-CWE**.
- **Ask for a replacement stick rather than a partial refund**, unless the refund is at least about C$170.
- 16GB alone is enough for most home-server workloads if needed.

## Next steps

- [x] Send the seller claim (replacement stick promised)
- [ ] When the replacement arrives: install it, then run memory tests with both sticks installed
- [ ] Check SSD health in CrystalDiskInfo (health %, power-on hours, data written)
- [ ] Run a 15–30 minute stress test with HWiNFO and check temperatures and fan behaviour
- [ ] Test all USB ports, Ethernet, Wi-Fi and the display outputs
- [ ] Update the BIOS and ME firmware from Windows (Lenovo Commercial Vantage or pcsupport.lenovo.com)
- [ ] BIOS (F1): After Power Loss → Power On, Wake on LAN on, optionally set a supervisor password (write it down)
- [ ] Install the NVMe SSD, then Ubuntu Server LTS on it with OpenSSH, using wired Ethernet (see [Installing Ubuntu on the NVMe SSD](#installing-ubuntu-on-the-nvme-ssd))

## Side notes

- **Graphics:** no slot for a graphics card. The only eGPU option is a messy M.2-to-OCuLink adapter, which uses up the M.2 slot. It probably has no Thunderbolt (confirm in PSREF).
- **Gaming, if it ever goes back to Windows:** fine for indie, older and lighter competitive games at low settings. Cloud gaming (GeForce Now, Xbox Cloud) works well for bigger games.
- **Media server:** Intel Quick Sync makes it good for hardware transcoding in Jellyfin or Plex.
