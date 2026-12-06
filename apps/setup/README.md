# SHAI Setup

SHAI Setup is the guided configuration application for the complete SHAI
environment. It shows the proposed Ubuntu cleanup, theme and architecture
choices before applying them. No cleanup is approved merely by installing it.

## Standalone Installation

```bash
sudo apt install curl python3 ca-certificates
curl -fL https://raw.githubusercontent.com/RyanHamze/SHAI/main/install.sh -o /tmp/shai-install.sh
bash /tmp/shai-install.sh --app setup
```

Run the command as your normal desktop user. Setup requests administrator access
only when you approve changes. Back up the computer before applying cleanup.

[Full installation instructions](../../docs/INSTALL_FROM_GITHUB.md) |
[User guide](../../docs/USER_GUIDE.md)
