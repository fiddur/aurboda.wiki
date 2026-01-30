# Recipes

Usage tips and scripts for extending Aurboda with custom data sources.

## Workstation Heartbeat Tags

Automatically track which computer you're using and whether you have an external monitor connected. Useful for correlating HRV/productivity with your work setup (standing desk vs laptop on sofa, etc.).

### What it does

Sends a tag every minute while your display is on:
- `computer:<hostname>:external-monitor` — when an external display is connected
- `computer:<hostname>:laptop-only` — when using just the laptop screen

Uses the `merge_span` parameter to merge consecutive tags into a single session, so you get clean time ranges instead of thousands of 1-minute tags.

### Setup

#### 1. Create API config

Create `~/.config/aurboda/config` with your API credentials:

```bash
mkdir -p ~/.config/aurboda
chmod 700 ~/.config/aurboda
cat > ~/.config/aurboda/config << 'EOF'
AURBODA_BASE_URL=https://your-aurboda-instance.example
AURBODA_TOKEN="your-api-token-here"
EOF
chmod 600 ~/.config/aurboda/config
```

#### 2. Install the script

Create `~/.local/bin/workstation-tag.sh`:

```bash
#!/bin/bash
# Workstation heartbeat tag for Aurboda
# Sends periodic tags indicating computer usage and display type
# Run via cron every minute

set -euo pipefail

CONFIG_FILE="$HOME/.config/aurboda/config"
DEVICE="$(hostname)"
MERGE_SPAN=180  # Merge tags within 3 minutes

# Load config
if [[ ! -f "$CONFIG_FILE" ]]; then
  exit 0  # Silently exit if not configured
fi
source "$CONFIG_FILE"

# Find active X display session
find_display() {
  # Try common display values
  for display in ":0" ":1"; do
    if DISPLAY="$display" xrandr --query &>/dev/null; then
      echo "$display"
      return 0
    fi
  done

  # Try from X socket files
  for socket in /tmp/.X11-unix/X*; do
    [[ -e "$socket" ]] || continue
    display=":${socket##*X}"
    if DISPLAY="$display" xrandr --query &>/dev/null; then
      echo "$display"
      return 0
    fi
  done

  return 1
}

# Check if monitor is actually on (not standby/off via DPMS)
is_monitor_on() {
  local display="$1"
  local xset_output
  xset_output=$(DISPLAY="$display" xset q 2>/dev/null) || return 0

  # Wayland doesn't have DPMS - assume on since we have a display session
  if echo "$xset_output" | grep -q "Server does not have the DPMS Extension"; then
    return 0
  fi

  # X11 with DPMS - check if monitor is on
  echo "$xset_output" | grep -q "Monitor is On"
}

# Check for external monitor (non-laptop panel)
has_external_monitor() {
  local display="$1"
  # Look for connected displays that aren't eDP (laptop) or LVDS (older laptops)
  DISPLAY="$display" xrandr --query 2>/dev/null | \
    grep -E "^[A-Z].*\bconnected\b" | \
    grep -qvE "^(eDP|LVDS)"
}

# Main
DISPLAY=$(find_display) || exit 0  # No display session, skip

# Only proceed if monitor is actually on
is_monitor_on "$DISPLAY" || exit 0

if has_external_monitor "$DISPLAY"; then
  display_type="external-monitor"
else
  display_type="laptop-only"
fi

tag="computer:${DEVICE}:${display_type}"
timestamp=$(date -u +%Y-%m-%dT%H:%M:%SZ)

# Send tag to Aurboda API
curl -sf -X POST "${AURBODA_BASE_URL}/api/tags" \
  -H "Authorization: Bearer ${AURBODA_TOKEN}" \
  -H "Content-Type: application/json" \
  -d "{\"tag\": \"${tag}\", \"start_time\": \"${timestamp}\", \"merge_span\": ${MERGE_SPAN}}" \
  >/dev/null 2>&1 || true  # Don't fail on API errors
```

Make it executable:

```bash
chmod +x ~/.local/bin/workstation-tag.sh
```

#### 3. Add cron job

Add to your crontab (`crontab -e`):

```
# Aurboda workstation heartbeat - sends tag every minute when display is active
* * * * * /home/YOUR_USERNAME/.local/bin/workstation-tag.sh
```

Or install from a crontab fragment:

```bash
crontab -l 2>/dev/null | cat - ~/.config/cron/aurboda.crontab | crontab -
```

### Testing

Run manually with debug output:

```bash
bash -x ~/.local/bin/workstation-tag.sh
```

Should show the tag being sent. Check your tags in Aurboda to verify.

### How it works

- **Display detection**: Uses `xrandr` to find an active display session
- **DPMS check** (X11): Only sends tags when monitor is on, not in standby/off
- **Wayland support**: Skips DPMS check (not available) and assumes display is on
- **External monitor detection**: Looks for connected displays that aren't `eDP` or `LVDS` (laptop panels)
- **Heartbeat pattern**: Cron runs every minute; `merge_span` merges into continuous sessions

### Correlation ideas

Once you have workstation tags, you can correlate with:
- **HRV**: Is your stress higher when on laptop-only (sofa) vs external-monitor (standing desk)?
- **Location**: Combined with location, distinguish "home office" from "laptop on couch"
- **RescueTime**: What apps do you use in each setup?
- **Steps**: Are you moving more with the standing desk setup?
