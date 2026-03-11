git clone https://github.com/preciousminecraft123098-wq/Minimalist-omarchy-waybar.git /tmp/repo && \
cp /tmp/repo/config.jsonc ~/.config/waybar/ && \
cp /tmp/repo/style.css ~/.config/waybar/ && \
rm -rf /tmp/repo && \
omarchy-restart-waybar
