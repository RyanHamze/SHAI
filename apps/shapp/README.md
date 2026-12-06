# SHAPP

SHAPP is SHAI's application and maintenance manager. It presents recommended
and optional tools, resource estimates, Docker architecture choices and Ubuntu
maintenance actions before adding approved work to the pending-changes list.

## Standalone Installation

```bash
sudo apt install curl python3 ca-certificates
curl -fL https://raw.githubusercontent.com/RyanHamze/SHAI/main/install.sh -o /tmp/shai-install.sh
bash /tmp/shai-install.sh --app shapp
```

Installing SHAPP alone does not run SHAI Setup or automatically install catalog
applications. Individual catalog actions can require internet access and sudo.

[Full installation instructions](../../docs/INSTALL_FROM_GITHUB.md) |
[User guide](../../docs/USER_GUIDE.md)
