# Security Policy

> **Warning:** This repository contains a working command-and-control (C2) / remote-access
> agent (`client.py`) and operator bot (`server.py`). It can execute shell commands,
> capture screenshots, log keystrokes, and transfer files on a host. It is **malware**
> in function, regardless of the "educational" framing in the README.
>
> Do not run, package, or deploy this outside an isolated, disposable lab VM that you
> own. Running it against any system you do not own and administer is a criminal offense
> in most jurisdictions (e.g. CFAA in the US, Computer Misuse Act in the UK).

## Intended use

This project is kept for **defensive research and detection engineering only**:

- Studying how C2-over-Discord beacons and command patterns look in logs.
- Building and testing detections (Sigma/YARA, proxy/DNS rules, EDR process rules).
- Academic discussion of C2 architecture and its failure modes.

It is **not** intended for, and must not be used for:

- Deployment on any host you do not own.
- Packaging or distributing as an executable.
- Any use involving real credentials, real user data, or third-party systems.

## Isolated lab rules

If you must execute the code to study it, contain it:

1. Use a **disposable VM** with snapshots taken before each run.
2. Use a **host-only / isolated network** with egress logging; no bridged adapter.
3. Disable **shared clipboard, shared folders, and drag-and-drop** between host and guest.
4. Register a **throwaway Discord bot and server** used only for this lab — never a real
   account, never a server shared with others.
5. Assume the VM is compromised after any run; discard it rather than reusing it.
6. Do not let the agent reach any system beyond the lab's logging proxy.

## Secret handling

- `.env` is git-ignored and must **never** be committed. Keep it empty or use dummy values
  in any sample or shared copy.
- Never commit `BOT_TOKEN`, `WEBHOOK_URL`, `ENCRYPTION_KEY`, or channel/guild IDs.
- If a real token or webhook URL was ever written to a file or pasted into a chat/log,
  treat it as **compromised**: revoke the bot token at the Discord Developer Portal and
  delete the webhook immediately.
- `build/` and `dist/` contain compiled artifacts and should not be committed.

## Detection signals

The following are useful for defenders (and for verifying your lab egress is working):

- Fixed-interval HTTP beacons to `discord.com/api/...` from a non-Discord process.
- Periodic `GET /channels/{id}/messages` polling and `POST /webhooks/...` uploads every 60s.
- `python`/`python.exe` spawning shells (`subprocess`, `shell=True`).
- Keyboard hook activity from a Python process (`pynput`).
- `.env` files on disk containing `BOT_TOKEN` or `WEBHOOK_URL`.
- Bot messages containing the literal `!cmd `, `HEARTBEAT|`, or base64 blobs.

## Reporting a vulnerability

This is a research sample, not a supported product. If you find a security defect in the
lab scaffolding (e.g. a path-traversal in the download handling that could escape the
lab, or a secret accidentally committed), report it privately rather than opening a
public issue:

- Open a private security advisory on the repository, **or**
- Email the maintainer listed in the repository profile.

Please do **not** attach live tokens, webhook URLs, or victim data to a report.

## Legal & ethical notice

This code is provided for education and defensive research only. The authors do not
condone or support unauthorized access, surveillance, or data theft. You are solely
responsible for complying with all applicable laws. If you are unsure whether a use is
lawful, do not proceed.
