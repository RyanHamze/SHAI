# SHAI

<p><img src="assets/shai-logo.svg" alt="SHAI" width="240"></p>

**Smart Home Automation and AI**

[User Guide](docs/USER_GUIDE.md) | [Install & Verify](docs/INSTALL_FROM_GITHUB.md) |
[Downloads](https://github.com/RyanHamze/SHAI/releases) | [Security](SECURITY.md)

SHAI is an installer add-on for a computer that already runs Ubuntu Desktop.
It helps repurpose that computer as a local smart-home and AI hub: choose your
apps, manage local AI and monitor the computer from SHAI's desktop tools.
It does not install or replace Ubuntu. Ubuntu remains your operating system.

### Individual Apps

You can install one SHAI application without applying Setup, debloating Ubuntu
or changing your theme. First make sure the download requirements are present:

```bash
sudo apt install curl python3 ca-certificates
```

Then copy and run only the command for the application you want:

**AIA**

```bash
curl -fL https://raw.githubusercontent.com/RyanHamze/SHAI/main/install.sh -o /tmp/shai-install.sh && bash /tmp/shai-install.sh --app aia
```

**SHEALTH**

```bash
curl -fL https://raw.githubusercontent.com/RyanHamze/SHAI/main/install.sh -o /tmp/shai-install.sh && bash /tmp/shai-install.sh --app health
```

**SHAPP**

```bash
curl -fL https://raw.githubusercontent.com/RyanHamze/SHAI/main/install.sh -o /tmp/shai-install.sh && bash /tmp/shai-install.sh --app shapp
```

**Metadata Cleaner**

```bash
curl -fL https://raw.githubusercontent.com/RyanHamze/SHAI/main/install.sh -o /tmp/shai-install.sh && bash /tmp/shai-install.sh --app metadata
```

**SHDef**

```bash
curl -fL https://raw.githubusercontent.com/RyanHamze/SHAI/main/install.sh -o /tmp/shai-install.sh && bash /tmp/shai-install.sh --app shdef
```

**SHAI Setup**

```bash
curl -fL https://raw.githubusercontent.com/RyanHamze/SHAI/main/install.sh -o /tmp/shai-install.sh && bash /tmp/shai-install.sh --app setup
```

Each command downloads the same public bootstrap, verifies the pinned release
and asks for sudo only when installation begins. The Setup option installs Setup
and, in 0.17.0, the independently removable SHDef component; no cleanup or theme
changes are applied until you approve them inside Setup. Do not run these commands
with `sudo bash`.

### SHDef

SHDef provides locally approved network-protection levels and editable commands
for each layer. `bash install.sh --app shdef` installs it independently, without
the shared SHAI runtime or Setup. Installation and status refresh do not activate
protection. Custom commands run as root and can weaken protection; review them
and keep local console access. SHDef is not a certified air gap.
See [SHDef in the user manual](docs/USER_GUIDE.md#shdef-local-network-protection).
SHDef is included in the 0.17.0 test prerelease.

After installation, the desktop SHAI folder contains your app launchers. Missing
apps have an Install entry. Removing AIA preserves shared model files, security
keys, integrations and Open WebUI. Its optional app-only cleanup clears chat and
resets UI preferences, not shared configuration.

## Read Before Installing

**Back up first. After you approve Setup, it can purge selected Ubuntu apps
and their system configuration, change desktop/privacy/sharing settings, and
switch scheduled updates to manual operation.** Review the displayed removal
scope. Setup does not target your personal documents or media, but a backup is
still essential. Uninstalling SHAI does not put removed apps or all settings back.

Current public test prerelease: **0.17.0**. You need **Ubuntu Desktop 26.04.x LTS
on a 64-bit Intel/AMD PC (amd64)**. This package is not for ARM/Raspberry Pi or
32-bit Ubuntu. Optional apps and AI models need additional resources and setup.

## Install In Ubuntu Terminal

Open Terminal on your Ubuntu desktop. Copy and run these lines in order:

```bash
sudo apt install curl python3 ca-certificates
curl -fL https://raw.githubusercontent.com/RyanHamze/SHAI/main/install.sh -o shai-install.sh
bash shai-install.sh
```

`sudo` asks for your Ubuntu administrator password. Type it and press Enter;
password characters normally do not appear. The first line installs download
tools and may ask you to confirm. The next lines download and run SHAI's installer.

Internet is needed for this download, verification and any missing dependencies.
No GitHub account is needed. You can inspect `shai-install.sh` before running it.
Run it as your normal desktop user, not with `sudo bash`; it asks for administrator
permission when required. Do not pipe a download straight into Bash.

The installer verifies the pinned package and signed release-validation
attestation, installs the platform, then opens SHAI Setup. **Installing alone
does not approve cleanup.** Read Setup's choices and approve only when ready.
If verification fails, stop; do not bypass it. Individual smart-home apps and
models are selected later in SHAPP or AIA, not all preinstalled.

[Installation and verification](docs/INSTALL_FROM_GITHUB.md) |
[Using SHAI](docs/USER_GUIDE.md) |
[Downloads](https://github.com/RyanHamze/SHAI/releases) |
[Security](SECURITY.md) |
[Third-party credits and licenses](docs/THIRD_PARTY_NOTICES.md)

## Applications

- **SHAI Setup:** review and approve initial configuration.
- **SHAPP:** select optional applications and maintenance tasks.
- **SHEALTH:** view local resource, service and network information.
- **AIA:** manage local AI models, integrations and supported voice tools.
- **Metadata Cleaner:** approved local ExifTool operations.

Features vary with the installed release, hardware and optional software.
Normal local operation is designed not to require cloud services; explicitly
requested downloads and update verification require internet access. The
browser proxy toggle is not a host-wide firewall or physical air gap.
When scheduled updates are disabled, you must check and apply security updates
manually using SHAPP or Ubuntu's tools.

SHAI and Aabey LLC are not affiliated with or endorsed by Canonical. Ubuntu is
a trademark of Canonical Ltd. SHAI is not an OS, distribution, ISO or replacement
shell. For detailed app instructions and limitations, read the
[SHAI User Manual](docs/USER_GUIDE.md).

## Distribution Repository

This repository contains the public installer entry point, user documentation,
credits, required third-party source/license material and release downloads.
Application development, tests, build/signing operations and internal records
are maintained separately and are not accepted into this public tree.

SHAI application code is not offered under a project-wide open-source license.
Copyright Aabey LLC; no additional license is granted by this repository beyond
applicable distribution/platform terms. Third-party material retains its own
licenses and rights. Distributed packages contain the executable code needed
to run the product; this policy does not claim that code is technically secret.
