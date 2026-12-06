# SHAI Metadata Cleaner

SHAI Metadata Cleaner provides a graphical interface for approved ExifTool
operations on selected files and files inside selected folders. It targets
privacy-related metadata while retaining file content and required file data.

## Standalone Installation

```bash
sudo apt install curl python3 ca-certificates
curl -fL https://raw.githubusercontent.com/RyanHamze/SHAI/main/install.sh -o /tmp/shai-install.sh
bash /tmp/shai-install.sh --app metadata
```

Review selected files before applying changes. Metadata removal can be
irreversible and should be tested on backed-up copies of important media.

[Full installation instructions](../../docs/INSTALL_FROM_GITHUB.md) |
[User guide](../../docs/USER_GUIDE.md)
