# AIA

AIA is SHAI's local AI center. It inventories hardware, recommends suitable
model sizes, manages supported local models, records integration configuration
and provides a lightweight local assistant interface. Online downloads remain
explicit and optional.

## Standalone Installation

```bash
sudo apt install curl python3 ca-certificates
curl -fL https://raw.githubusercontent.com/RyanHamze/SHAI/main/install.sh -o /tmp/shai-install.sh
bash /tmp/shai-install.sh --app aia
```

Models and optional inference engines are not silently downloaded. AIA's local
assistant is not granted unrestricted system control by installation alone.

[Full installation instructions](../../docs/INSTALL_FROM_GITHUB.md) |
[User guide](../../docs/USER_GUIDE.md)
