# Home Assistant Role

Deploys Home Assistant Container with supporting services via Docker Compose.

## Overview

This role deploys a complete Home Assistant stack including:

- **Home Assistant Core** - Smart home automation platform
- **Cloudflared** - Secure tunnel for external access (optional)
- **Code Server** - VS Code in browser for config editing (optional)
- **ESPHome** - ESP device management (optional)
- **SSH Terminal** - Remote shell access (optional)
- **Samba** - Network file sharing (optional)

## Requirements

- Ubuntu 22.04+ target host
- Docker & Docker Compose (installed by role if missing)
- GitHub PAT for repository access
- Cloudflare tunnel token (if `enable_cloudflared: true`)

## Deployment Modes

| Mode | Use Case | Behavior |
|------|----------|----------|
| **Maintenance** (default) | Config updates | Syncs YAML from Git, preserves `.storage/` (runtime state) |
| **Disaster Recovery** | Fresh install / restore | Full cleanup, restores `.storage/` from backup |

```bash
# Maintenance mode (default)
ansible-playbook site.yml -i inventories/ha_target_local.ini -l ha_target

# Disaster recovery mode
ansible-playbook site.yml -i inventories/ha_target_local.ini -l ha_target -e maintenance_mode=false
```

## Role Variables

### Required (via environment or extra-vars)

| Variable | Description |
|----------|-------------|
| `GH_USERNAME` | GitHub username for repo access |
| `GH_PAT` | GitHub Personal Access Token |
| `CF_TUNNEL_TOKEN` | Cloudflare tunnel token (when cloudflared enabled) |
| `HA_BACKUP_ENCRYPT_KEY` | Encryption key for HA backups (injected into `.storage/backup` after every deploy) |
| `HA_LONG_LIVED_TOKEN_GH_ACTIONS_GIT_SYNC` | Long-lived token for GitHub Actions API access (injected into `.storage/auth` after every deploy) |
| `HA_USER_USERNAME` | Bootstrap user (fresh install only) |
| `HA_USER_PASSWORD` | Bootstrap password (fresh install only) |

### Configurable (in `group_vars/all.yml`)

| Variable | Default | Description |
|----------|---------|-------------|
| `ha_version` | `stable` | HA version tag |
| `ha_host_port` | `8123` | Host port for HA web UI |
| `enable_cloudflared` | `true` | Enable Cloudflare tunnel |
| `enable_code_server` | `true` | Enable VS Code server |
| `enable_esphome` | `true` | Enable ESPHome |
| `enable_ssh_terminal` | `true` | Enable SSH access |
| `enable_samba` | `true` | Enable Samba shares |
| `enable_argon_fan` | `true` | Enable Argon One case fan control |
| `argon_fan_curve_default` | See below | Fan speed curve (temp=speed%) |

## Directory Structure

```
Target host:
~/homelab/target/
├── ha-stack-ansible/           # Docker Compose project
│   ├── docker-compose.yml
│   ├── .ha_version.lock        # Pinned HA version
│   └── data/                   # Service data (code-server, esphome, ssh)
└── homeassistant-ansible/
    └── config/                 # HA configuration
        ├── configuration.yaml
        ├── automations.yaml
        ├── .storage/           # Runtime state (protected)
        └── ...
```

## Config Sync Flow

```mermaid
flowchart LR
    subgraph GitHub
        Git[(homelab-config)]
    end

    subgraph PROD[Target Host]
        YAML[YAML Config]
        Storage[.storage/]
    end

    subgraph Backup
        BK[(Backup)]
    end

    Git -->|Maintenance Deploy| YAML
    YAML -->|Sync Workflow| Git
    Storage -->|Backup| BK
    BK -->|DR Restore| Storage
```

| Content | Git | Backup |
|---------|-----|--------|
| YAML files (configuration.yaml, automations.yaml, etc.) | Bidirectional sync | Included |
| `.storage/` (runtime state, UI config) | Excluded | Protected |

---

## Dashboard Reference

### Solar Dashboard

![Solar Dashboard](docs/images/solar-dashboard.png)

The Solar dashboard monitors the automated battery charging system.

#### Solar Battery Automation (left panel)

| Element | Description |
|---------|-------------|
| **Automation Enabled** | Master switch for the night-charge automation |
| **Should Charge Tonight** | Calculated binary sensor: `forecast < 12.29 kWh` |
| **Allow Grid Charging** | Actual inverter switch (controlled by automation) |
| **Last Decision** | What the automation decided: `charge`, `no_charge_floor_protection` (partial top-up), or `no_charge` |
| **Decision For Date** | The date this charging decision applies to (tomorrow) |
| **Logged Forecast** | Forecast at decision time (for validation) |
| **Logged Actual** | Actual production logged next day |

#### Gauges (top center)

| Gauge | Description |
|-------|-------------|
| **Forecast Tomorrow** | Predicted solar production (kWh) from Forecast.Solar |
| **Actual Today** | Real production so far today from inverter |

**Color coding:**
- Green (>= 12.29 kWh): Sufficient sun, no grid charging needed
- Yellow (8-12.29 kWh): Borderline
- Red (< 8 kWh): Low sun, grid charging recommended

#### Forecast vs Actual (center)

14-day history comparing:
- Blue: Forecasted production
- Yellow: Actual production

Helps validate forecast accuracy over time.

#### Charge Decision History (top right)

14-day overview showing:
- Decision: `charge` (yellow) or `skip`
- Should Charge: Binary sensor state
- Grid Charging: Actual inverter switch state

#### Live Solar Production (right)

24-hour view with:
- PV Generation: Real-time production curve
- Forecast Today: Predicted (horizontal line)
- Forecast Tomorrow: Next day prediction

#### Threshold Info (bottom right)

Explains the decision logic:
- **Threshold**: 12.29 kWh = 15.36 kWh battery × 0.8 safety factor
- **Forecast < threshold** → Charge from grid to 100% (night rate)
- **Forecast >= threshold** AND SOC >= floor protection target → Skip charging (solar suffices)
- **Forecast >= threshold** BUT SOC < floor protection target → Partial top-up to the target SOC only (floor protection, see below)

#### Floor Protection

The forecast-based decision above only asks "will tomorrow's sun refill the battery?" — it does not
check whether *tonight's* starting SOC will survive until sunrise. The Solis inverter has its own,
independent **Overdischarge SOC** protection (`number.solis_s5_eh1p_overdischarge_soc`, 20%): the
moment SOC drops to this floor, the inverter stops discharging the battery for household load and
hands the full load to the grid instead — unplanned, regardless of the night-charge decision.

Floor protection closes this gap: even on a `no_charge` night, if current SOC is below
`input_number.solar_floor_protection_target_soc` (default 40%), the automation still enables grid
charging, but with the SoC cutoff set to that target instead of 100% — a partial top-up just large
enough to clear the floor, not a full night charge. See
[`docs/SOLAR_BATTERY_AUTOMATION.md`](docs/SOLAR_BATTERY_AUTOMATION.md#floor-protection) for how the
40% target was derived from real household-load data.

---

## Documentation

| Document | Description |
|----------|-------------|
| [Solar Battery Automation](docs/SOLAR_BATTERY_AUTOMATION.md) | Complete technical documentation: algorithm, backtest results, troubleshooting |

---

## Usage Examples

### Fresh deployment (new host)

```bash
# Set required environment variables
export GH_USERNAME="your-username"
export GH_PAT="ghp_..."
export CF_TUNNEL_TOKEN="..."
export HA_BACKUP_ENCRYPT_KEY="..."
export HA_LONG_LIVED_TOKEN_GH_ACTIONS_GIT_SYNC="..."
export HA_USER_USERNAME="admin"
export HA_USER_PASSWORD="..."

# Run disaster recovery mode
ansible-playbook site.yml \
  -i inventories/ha_target_remote.ini \
  -l ha_target \
  -e maintenance_mode=false
```

### Config update (existing host)

```bash
# Maintenance mode (default) - preserves runtime state
ansible-playbook site.yml \
  -i inventories/ha_target_local.ini \
  -l ha_target
```

### Emergency version override

```bash
ansible-playbook site.yml \
  -i inventories/ha_target_local.ini \
  -l ha_target \
  -e ha_version_override=2025.1.0
```

---

## Container Access

| Service | URL | Port |
|---------|-----|------|
| Home Assistant | `http://<target-ip>:8123` | 8123 |
| Code Server | `http://<target-ip>:8443` | 8443 |
| ESPHome | `http://<target-ip>:6052` | 6052 |
| SSH | `ssh -p 2222 <target-ip>` | 2222 |

> Replace `<target-ip>` with your host's IP address (e.g., from `ansible_host` in your inventory).

### Marketplace (HACS replacement — no sidebar icon)

Since HA 2026.11.x, the built-in **Marketplace** integration replaces HACS. It has been
configured on this install since 2025-07-23 and takes over any legacy
`custom_components/hacs` install automatically on every normal start — including deleting
the old HACS files via `shutil.rmtree()` (`homeassistant/components/marketplace/migration.py`).
This is intentional, not a bug: don't try to reinstall/restore HACS.

By design it does **not** get a sidebar icon (`show_in_sidebar=False` in
`homeassistant/components/marketplace/__init__.py` — "reached from the Settings dashboard, so
it never shows in the sidebar"). Ways to reach it:

| Method | How |
|--------|-----|
| **Settings UI (most reliable)** | Settings → Devices & Services → find the "Marketplace" integration card → open it |
| Public URL (Cloudflare tunnel) | `https://dreamlead.be/marketplace` — also linked from the maintenance dashboard |
| Direct URL (by IP) | `http://<target-ip>:8123/marketplace` |
| Direct URL (by mDNS) | `http://homeassistant.local:8123/marketplace` |
| Old HACS bookmark | `http://<target-ip>:8123/hacs` auto-redirects to `/marketplace` |

First use requires accepting a one-time warning inside the Marketplace panel itself —
install/update actions fail silently until that's done (the dialog that references "the
Marketplace" and reading its warning first is this exact step).

---

## Argon One Fan Configuration

When `enable_argon_fan: true`, the role installs and configures the Argon One case fan daemon.

> **Note:** Only runs on Raspberry Pi (ARM architecture). Automatically skipped on x86/x64.

**Default fan curve:**

| Temp | Fan Speed |
|------|-----------|
| < 45°C | Off |
| 45°C | 25% |
| 55°C | 40% |
| 65°C | 70% |
| 75°C | 100% |

> Note: The Argon One hardware has a minimum effective fan speed of 25%.

**Custom fan curve:**

Override in `group_vars/all.yml` or via extra-vars:

```yaml
argon_fan_curve_default: |
  40=25
  50=50
  60=75
  70=100
```
