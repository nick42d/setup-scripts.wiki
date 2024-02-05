Welcome to the setup-scripts wiki!
* hyprland
* waybar
* fuzzel
* sddm (if not using gnome)
* eos-sddm-theme (if not using gnome)
`Warning: Not yet git cloned`
`# Apps`
`helix`
`fish`
`fisher`
`google-chrome`
`kitty`
`broot`
`nerd-fonts-git`
`# paru?`
`# Laptop setup`
`# Enable bluetooth and start it`
`systemctl enable bluetooth.service`
`systemctl start bluetooth.service`
`# Install Tuxedo control center`
`# Not currently working`
`yay -Syu tuxedo-control-center-bin`
`# install tide (need to be inside fish shell)`
`# note - need to delete _tide_init.fish`
`fisher install IlanCosman/tide@v6`
`# tide config doesn't seem to work.`
`# tide config can be run as a single command so maybe do that instead.`