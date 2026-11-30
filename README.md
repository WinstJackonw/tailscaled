# Magisk Tailscaled

This repository contains a Magisk and KernelSU module for running Tailscale on rooted Android devices.

## Prerequisites
- Magisk or KernelSU

## Quick Start & Installation

1. Download the latest zip file from the [Releases](https://github.com/mgksu/tailscaled/releases/latest) page.
2. Install the downloaded zip file using Magisk & reboot your phone.
3. Open the Terminal.
4. Run `tailscale up --ssh --accept-dns=false` to initiate login.You can skip ssh if you don't need it.
5. Run 'tailscale ip' to retrieve your Tailscale IP.

After installation, the Tailscale daemon (`tailscaled`) will run automatically on boot.

## Build

Releases no longer use the Android NDK. CI compiles `tailscaled` straight from the upstream `cmd/tailscaled` package as a **static Linux AArch64 binary** (`CGO_ENABLED=0`, tags `ts_include_cli,ts_omit_systray`) and fails the build if the payload still carries an `INTERP` or `NEEDED` entry in its ELF headers.

Compared with earlier releases:

- **No NDK dynamic linking.** The binary is fully static, so it needs neither `/system/bin/linker64` nor the Android bionic C library.
- **No UPX.** The payload is shipped uncompressed (≈30 MB installed, ≈12 MB in the zip), which avoids the unpacking cost and instability at boot.
- **32-bit userspace supported.** On an ARM64 kernel the static AArch64 binary runs under a 32-bit Android userspace too. The installer executes `tailscale --version` as a probe instead of trusting the installer's `$ARCH`.

## Limitation

- Requires an ARM64 kernel, since the payload is AArch64. A 32-bit kernel aborts the installation.

## Tailscale SSH 
- For ssh home directory is created at `/data/ssh/root` with Bourne shell (sh) as default shell.
- If you want to change to zsh or any other shell create a file `/data/ssh/root/.profile` with below content assuming you have installed zsh through termux.
```
export PATH="/data/data/com.termux/files/usr/bin:$PATH"
export SHELL="zsh"
exec zsh
```

## Available command

- `tailscale`: This command  execute tailscale operation.
- `tailscaled`: This command execute tailscaled daemon operation.
- `tailscaled.service`: This command for manage tailscaled service, you can start,stop,restart daemon and view live logs the tailscaled operation.

### Cannot access other tailnet devices

1. Verify that `tailscaled.service` is running. If not, restart it with `tailscaled.service restart`.
2. Check if your device is connected to tailscaled and try a ping connection with `tailscale ping <your_tailnet_ip>`.
3. Verify the port you want to access is accessible. You can do this by accessing it with another tailscale device or using the Tailscale Android App.

### Other Error & Bugs

You can explore to the issue tab, if there not exists, you can open issue, for help me resolve the problem, you can include fresh log.

1. Restart tailscaled with `tailscaled.service restart`
2. Reproduce what are you doing which has problem.
3. Get log at `tailscaled.service log`

## Notes

This module is confirmed to be supported for KernelSU

When the service starts, `tailscaled.service` adds a policy routing rule for IPv4 and IPv6 so that Android's `netd` keeps control of uplink selection:

```
ip rule add pref 5200 fwmark 0x80000/0xff0000 goto 10000
```

Android marks its own sockets with `0x80000` and evaluates them before Tailscale's routing rules. Without this rule, the daemon's routing table can hijack the whole uplink and the device loses connectivity. The rule is added idempotently, so restarting the service will not duplicate it.

## Credits

- [ANASFANANI & AUTHORS](https://github.com/anasfanani/Magisk-Tailscaled). for the repo structure.
