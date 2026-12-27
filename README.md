sudo pacman -S plasma-desktop plasma-login-manager plasma-nm plasma-pa paru qbittorrent dolphin ghostty steam kate kde-gtk-config inter-font ark unzip unrar flatpak partitionmanager libheif openssh mullvad-vpn tuned-cachy tuned-cachy-ppd kscreen xdg-terminal-exec cachyos-firefox-settings haruna cachy-update proton-cachyos-slr ttf-jetbrains-mono


sudo nano /etc/default/limine


add the acpi into the cmdline

acpi_backlight=native amdgpu.backlight=0 

sudo limine-update

sudo systemctl enable --now mullvad-daemon.service

sudo systemctl enable plasmalogin.service


sudo reboot

mkdir -p ~/.config

printf '%s\n' 'org.kde.kwi.desktop' > ~/.config/xdg-terminals.list

pacman -Qi xdg-terminal-exec || sudo pacman -S xdg-terminal-exec
xdg-terminal-exec --print-cmd

do cachy hello stuff

change settings like login and lock, change theme to union

do window rules and shortcut imports and add virtual desktops

change font to inter

change start menu to not show new apps

change colour profile in kscreen


have taskbar be this order - settings packageinstaller dolphin firefox kwi steam

sudo ln -sf /run/systemd/resolve/stub-resolv.conf /etc/resolv.conf


sudo sed -i 's/^#\?DefaultTimeoutStopSec=.*/DefaultTimeoutStopSec=5s/' /etc/systemd/system.conf

sudo sed -i 's/^#\?DefaultTimeoutStopSec=.*/DefaultTimeoutStopSec=5s/' /etc/systemd/user.conf


sudo sed -i 's/^#\?SystemMaxUse=.*/SystemMaxUse=200M/' /etc/systemd/journald.conf

balooctl6 disable

balooctl6 purge

systemctl --user mask kde-baloo.service

echo 'eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"' >> ~/.bashrc

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"

brew install rhoopr/kei/kei

mkdir -p ~/.config

echo "org.kde.kwi.desktop" > ~/.config/xdg-terminals.list

ssh mc@192.168.1.165

install curseforge

curseforge to favourites

install steam, games etc, sign into all sites

