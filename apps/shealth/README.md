# SHEALTH

SHEALTH is SHAI's local system dashboard. It summarizes host health, services,
network activity, Docker status, firewall state, energy estimates and relevant
logs. It is a monitoring interface, not a replacement for Ubuntu's own tools.

## Standalone Installation

```bash
sudo apt install curl python3 ca-certificates
curl -fL https://raw.githubusercontent.com/RyanHamze/SHAI/main/install.sh -o /tmp/shai-install.sh
bash /tmp/shai-install.sh --app health
```

Some panels remain unavailable until their optional service or monitoring tool
is installed. Standalone installation does not run cleanup or change the theme.

[Full installation instructions](../../docs/INSTALL_FROM_GITHUB.md) |
[User guide](../../docs/USER_GUIDE.md)
