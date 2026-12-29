curl -fsSL https://raw.githubusercontent.com/tacto44/tacto44/master/install.sh | fish

sudo pacman -S plasma-desktop plasma-login-manager plasma-nm plasma-pa paru qbittorrent dolphin ghostty steam kate kde-gtk-config inter-font ark unzip unrar flatpak partitionmanager libheif openssh mullvad-vpn power-profiles-daemon kscreen cachyos-firefox-settings haruna cachy-update proton-cachyos-slr koko kwalletmanager kwallet-pam fish nicotine+


sudo nano /etc/default/limine

add the acpi into the cmdline

acpi_backlight=native amdgpu.backlight=0 

sudo limine-update

sudo systemctl enable --now mullvad-daemon.service

sudo systemctl enable plasmalogin.service


sudo reboot


do cachy hello stuff

change settings like login and lock, change theme to union

do window rules and shortcut imports and add virtual desktops

change font to inter

change start menu to not show new apps

change colour profile in kscreen


have taskbar be this order - settings packageinstaller dolphin firefox ghostty steam

nano ~/.config/ghostty/config.ghostty

add these lines to the very bottom of the file

font-size = 11

window-width = 130

window-height = 32

scrollbar = never

chsh -s /usr/bin/fish

copy config.jsonc into the .config/fastfetch folder

above requires logout to take affect

sudo ln -sf /run/systemd/resolve/stub-resolv.conf /etc/resolv.conf && \
sudo sed -i 's/^#\?DefaultTimeoutStopSec=.*/DefaultTimeoutStopSec=5s/' /etc/systemd/system.conf && \
sudo sed -i 's/^#\?DefaultTimeoutStopSec=.*/DefaultTimeoutStopSec=5s/' /etc/systemd/user.conf && \
sudo sed -i 's/^#\?SystemMaxUse=.*/SystemMaxUse=200M/' /etc/systemd/journald.conf && \
balooctl6 disable && \
balooctl6 purge && \
systemctl --user mask kde-baloo.service

echo 'eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"' >> ~/.bashrc

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"

mkdir -p ~/.config/fish

nano ~/.config/fish/config.fish

eval (/home/linuxbrew/.linuxbrew/bin/brew shellenv)

add the above line into the config

brew install rhoopr/kei/kei


ssh mc@192.168.1.165

install curseforge

curseforge to favourites

install steam, games etc, sign into all sites

