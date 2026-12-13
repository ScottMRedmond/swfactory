# The factory's own enrolment: the base image already has Node 22 for the
# runner and task scripts; this adds uv and Python for the orchestrator.
FROM ghcr.io/scottmredmond/factory-base:latest

COPY --from=ghcr.io/astral-sh/uv:0.13.10 /uv /uvx /usr/local/bin/

# The orchestrator's tests run on the Python the deployment uses. Installed
# for the image's user (agent), who runs setup and the check.
RUN uv python install 3.14
