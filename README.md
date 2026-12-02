# eku-default-config-sway

Default configuration for the ekuOS Sway session. The repository mirrors the
installed filesystem:

- `etc/sway/config.d/50-eku-default.conf` – font, gaps, borders, window
  colors, and background, included by the packaged `/etc/sway/config`.

Users can override these settings in `~/.config/sway/config`. Civilight
packages every file except those listed in `.civilightignore`.
