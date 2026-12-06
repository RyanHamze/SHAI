# SHDef

SHDef provides locally approved network-protection levels with editable command
layers and detailed local logging. Adjacent level changes are deliberate and
require administrator approval. SHDef is not a certified physical air gap.

## Standalone Installation

```bash
sudo apt install curl python3 ca-certificates
curl -fL https://raw.githubusercontent.com/RyanHamze/SHAI/main/install.sh -o /tmp/shai-install.sh
bash /tmp/shai-install.sh --app shdef
```

Installation and status refresh do not activate a protection level. Review
custom commands carefully because approved level actions run as root, and keep
local console access before testing network isolation.

[SHDef user guide](../../docs/USER_GUIDE.md#shdef-local-network-protection) |
[Full installation instructions](../../docs/INSTALL_FROM_GITHUB.md)
