# Architecture — openwrt-config

```mermaid
flowchart LR
  Inv["nix-config/inventory.nix"] -->|gen-ansible-inventory| Ini["ansible/inventory.ini"]
  Vars["ansible/group_vars/*.yml"] --> Play["ansible/site.yml"]
  Ini --> Play
  Play --> Roles["ansible/roles/* (network, wifi, wireguard, crowdsec, ui)"]
  CI[".github/workflows/ci.yaml"] --> Render["ci/render-templates.yml + shellcheck"]
```

## Components

| Component | Purpose | Key Files |
|---|---|---|
| Inventory & Group Vars | Router topology, board profiles (`bpi-r4`, `orbi-rbr50`), VLANs, and SOPS-resolved secrets. | `ansible/inventory.ini`, `ansible/group_vars/all.yml`, `ansible/group_vars/gateways.yml`, `ansible/group_vars/mesh_nodes.yml` |
| Playbooks | Full router configuration (`site.yml`), state capture (`capture.yml`), and emergency quarantine (`quarantine.yml`). | `ansible/site.yml`, `ansible/capture.yml`, `ansible/quarantine.yml` |
| Roles & Templates | Modular UCI shell-script templates for networking, Wi-Fi, WireGuard, CrowdSec, and status UI. | `ansible/roles/network/templates/network-config.sh.j2`, `ansible/roles/wifi/templates/wifi-config.sh.j2`, `ansible/roles/ui/templates/hub.html.j2` |
| CI Validation | `yamllint`, `ansible-lint`, `--syntax-check`, offline template rendering with dummy secrets, and `shellcheck` on rendered scripts. | `.github/workflows/ci.yaml`, `ci/render-templates.yml`, `ci/dummy-secrets.yml`, `Justfile` |

## Invariants

1. **Inventory SSOT:** `ansible/inventory.ini` is derived from `nix-config/inventory.nix`; never diverge router IPs or board mappings by hand.
2. **Offline template verification:** Every `.sh.j2` template must render cleanly against `ci/dummy-secrets.yml` and pass `shellcheck -s sh` before merge.
