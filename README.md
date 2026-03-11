Clone this repo, copy the configuration files, and restart Waybar:

```bash
git clone https://github.com/preciousminecraft123098-wq/Minimalist-omarchy-waybar.git /tmp/repo && \
cp /tmp/repo/*.jsonc ~/.config/waybar/ && \
cp /tmp/repo/style.css ~/.config/waybar/ && \
rm -rf /tmp/repo && \
omarchy-restart-waybar
