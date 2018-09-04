# Ubuntu 18.04

1. `sudo` without password
2. ZSH
3. YubiKey
4. Antigen
5. Powerline
6. Tilix and Nord
7. U2F Firefox
8. Themes
9. Fonts
10. GNOME Extensions

## 3. YubiKey

```bash
sudo apt install -y scdaemon
```

## 8. GNOME Themes

```
mkdir -p $HOME/.icons $HOME/.themes
git clone https://github.com/keeferrourke/la-capitaine-icon-theme.git $HOME/.icons/la-capitaine-icon-theme
git clone https://github.com/Optixal/Mist-theme.git $HOME/.themes/Mist-git
ln -s $HOME/.themes/Mist-git/Mist $HOME/.themes/Mist
sudo apt install -y arc-theme
## It is probably really this theme? https://github.com/NicoHood/arc-theme
gsettings set org.gnome.desktop.interface gtk-theme "Arc"
gsettings set org.gnome.desktop.interface icon-theme "la-capitaine-icon-theme"
gsettings set org.gnome.desktop.wm.preferences theme "Mist-fork"
```

## 9. Fonts

[Credit](https://github.com/adobe-fonts/source-code-pro/issues/17#issuecomment-233178247)

```bash
[ -d $HOME/.local/share/fonts ] || mkdir -p $HOME/.local/share/fonts
git clone --depth 1 --branch master https://github.com/powerline/fonts.git $HOME/.local/share/fonts/powerline
git clone --depth 1 --branch release https://github.com/adobe-fonts/source-sans-pro.git $HOME/.local/share/fonts/ssp
git clone --depth 1 --branch release https://github.com/adobe-fonts/source-code-pro.git $HOME/.local/share/fonts/scp
$HOME/.local/share/fonts/powerline/install.sh
fc-cache -f -v
gsettings set org.gnome.desktop.interface document-font-name "Source Sans Pro 11"
gsettings set org.gnome.desktop.interface font-name "Source Sans Pro 11"
gsettings set org.gnome.desktop.interface monospace-font-name "Source Code Pro for Powerline 13"
gsettings set org.gnome.desktop.wm.preferences titlebar-font "Source Sans Pro Semi-Bold 11"
```

## 10. GNOME Extensions

* [Caffeine](https://extensions.gnome.org/extension/517/caffeine/)

```
gnomeshell-extension-manage --install --extension-id 517 --version 3.26 --user
```

* [CPU Power Manager](https://extensions.gnome.org/extension/945/cpu-power-manager/)

```
gnomeshell-extension-manage --install --extension-id 945 --version 3.26 --user
```

* [Dash to Panel](https://extensions.gnome.org/extension/1160/dash-to-panel/)

```
gnomeshell-extension-manage --install --extension-id 1160 --user
org.gnome.shell.extensions.dash-to-dock :: activate-single-window :: type b  = true
org.gnome.shell.extensions.dash-to-dock :: animate-show-apps :: type b  = true
org.gnome.shell.extensions.dash-to-dock :: animation-time :: type d  = 0.20000000000000001
org.gnome.shell.extensions.dash-to-dock :: app-ctrl-hotkey-1 :: type as  = ['<Ctrl><Super>1']
org.gnome.shell.extensions.dash-to-dock :: app-ctrl-hotkey-10 :: type as  = ['<Ctrl><Super>0']
org.gnome.shell.extensions.dash-to-dock :: app-ctrl-hotkey-2 :: type as  = ['<Ctrl><Super>2']
org.gnome.shell.extensions.dash-to-dock :: app-ctrl-hotkey-3 :: type as  = ['<Ctrl><Super>3']
org.gnome.shell.extensions.dash-to-dock :: app-ctrl-hotkey-4 :: type as  = ['<Ctrl><Super>4']
org.gnome.shell.extensions.dash-to-dock :: app-ctrl-hotkey-5 :: type as  = ['<Ctrl><Super>5']
org.gnome.shell.extensions.dash-to-dock :: app-ctrl-hotkey-6 :: type as  = ['<Ctrl><Super>6']
org.gnome.shell.extensions.dash-to-dock :: app-ctrl-hotkey-7 :: type as  = ['<Ctrl><Super>7']
org.gnome.shell.extensions.dash-to-dock :: app-ctrl-hotkey-8 :: type as  = ['<Ctrl><Super>8']
org.gnome.shell.extensions.dash-to-dock :: app-ctrl-hotkey-9 :: type as  = ['<Ctrl><Super>9']
org.gnome.shell.extensions.dash-to-dock :: app-hotkey-1 :: type as  = ['<Super>1']
org.gnome.shell.extensions.dash-to-dock :: app-hotkey-10 :: type as  = ['<Super>0']
org.gnome.shell.extensions.dash-to-dock :: app-hotkey-2 :: type as  = ['<Super>2']
org.gnome.shell.extensions.dash-to-dock :: app-hotkey-3 :: type as  = ['<Super>3']
org.gnome.shell.extensions.dash-to-dock :: app-hotkey-4 :: type as  = ['<Super>4']
org.gnome.shell.extensions.dash-to-dock :: app-hotkey-5 :: type as  = ['<Super>5']
org.gnome.shell.extensions.dash-to-dock :: app-hotkey-6 :: type as  = ['<Super>6']
org.gnome.shell.extensions.dash-to-dock :: app-hotkey-7 :: type as  = ['<Super>7']
org.gnome.shell.extensions.dash-to-dock :: app-hotkey-8 :: type as  = ['<Super>8']
org.gnome.shell.extensions.dash-to-dock :: app-hotkey-9 :: type as  = ['<Super>9']
org.gnome.shell.extensions.dash-to-dock :: apply-custom-theme :: type b  = false
org.gnome.shell.extensions.dash-to-dock :: app-shift-hotkey-1 :: type as  = ['<Shift><Super>1']
org.gnome.shell.extensions.dash-to-dock :: app-shift-hotkey-10 :: type as  = ['<Shift><Super>0']
org.gnome.shell.extensions.dash-to-dock :: app-shift-hotkey-2 :: type as  = ['<Shift><Super>2']
org.gnome.shell.extensions.dash-to-dock :: app-shift-hotkey-3 :: type as  = ['<Shift><Super>3']
org.gnome.shell.extensions.dash-to-dock :: app-shift-hotkey-4 :: type as  = ['<Shift><Super>4']
org.gnome.shell.extensions.dash-to-dock :: app-shift-hotkey-5 :: type as  = ['<Shift><Super>5']
org.gnome.shell.extensions.dash-to-dock :: app-shift-hotkey-6 :: type as  = ['<Shift><Super>6']
org.gnome.shell.extensions.dash-to-dock :: app-shift-hotkey-7 :: type as  = ['<Shift><Super>7']
org.gnome.shell.extensions.dash-to-dock :: app-shift-hotkey-8 :: type as  = ['<Shift><Super>8']
org.gnome.shell.extensions.dash-to-dock :: app-shift-hotkey-9 :: type as  = ['<Shift><Super>9']
org.gnome.shell.extensions.dash-to-dock :: autohide :: type b  = true
org.gnome.shell.extensions.dash-to-dock :: autohide-in-fullscreen :: type b  = false
org.gnome.shell.extensions.dash-to-dock :: background-color :: type s  = '#ffffff'
org.gnome.shell.extensions.dash-to-dock :: background-opacity :: type d  = 0.80000000000000004
org.gnome.shell.extensions.dash-to-dock :: bolt-support :: type b  = true
org.gnome.shell.extensions.dash-to-dock :: click-action :: enum 'skip' 'minimize' 'launch' 'cycle-windows' 'minimize-or-overview' 'previews' 'quit'  = 'previews'
org.gnome.shell.extensions.dash-to-dock :: custom-background-color :: type b  = false
org.gnome.shell.extensions.dash-to-dock :: customize-alphas :: type b  = false
org.gnome.shell.extensions.dash-to-dock :: custom-theme-customize-running-dots :: type b  = true
org.gnome.shell.extensions.dash-to-dock :: custom-theme-running-dots-border-color :: type s  = '#e95420'
org.gnome.shell.extensions.dash-to-dock :: custom-theme-running-dots-border-width :: type i  = 0
org.gnome.shell.extensions.dash-to-dock :: custom-theme-running-dots-color :: type s  = '#e95420'
org.gnome.shell.extensions.dash-to-dock :: custom-theme-shrink :: type b  = true
org.gnome.shell.extensions.dash-to-dock :: dash-max-icon-size :: type i  = 48
org.gnome.shell.extensions.dash-to-dock :: dock-fixed :: type b  = true
org.gnome.shell.extensions.dash-to-dock :: dock-position :: enum 'TOP' 'RIGHT' 'BOTTOM' 'LEFT'  = 'LEFT'
org.gnome.shell.extensions.dash-to-dock :: extend-height :: type b  = true
org.gnome.shell.extensions.dash-to-dock :: force-straight-corner :: type b  = false
org.gnome.shell.extensions.dash-to-dock :: height-fraction :: type d  = 0.90000000000000002
org.gnome.shell.extensions.dash-to-dock :: hide-delay :: type d  = 0.20000000000000001
org.gnome.shell.extensions.dash-to-dock :: hot-keys :: type b  = true
org.gnome.shell.extensions.dash-to-dock :: hotkeys-overlay :: type b  = true
org.gnome.shell.extensions.dash-to-dock :: hotkeys-show-dock :: type b  = true
org.gnome.shell.extensions.dash-to-dock :: icon-size-fixed :: type b  = true
org.gnome.shell.extensions.dash-to-dock :: intellihide :: type b  = true
org.gnome.shell.extensions.dash-to-dock :: intellihide-mode :: enum 'ALL_WINDOWS' 'FOCUS_APPLICATION_WINDOWS' 'MAXIMIZED_WINDOWS'  = 'ALL_WINDOWS'
org.gnome.shell.extensions.dash-to-dock :: isolate-monitors :: type b  = false
org.gnome.shell.extensions.dash-to-dock :: isolate-workspaces :: type b  = false
org.gnome.shell.extensions.dash-to-dock :: max-alpha :: type d  = 0.80000000000000004
org.gnome.shell.extensions.dash-to-dock :: middle-click-action :: enum 'skip' 'minimize' 'launch' 'cycle-windows' 'minimize-or-overview' 'previews' 'quit'  = 'launch'
org.gnome.shell.extensions.dash-to-dock :: min-alpha :: type d  = 0.20000000000000001
org.gnome.shell.extensions.dash-to-dock :: minimize-shift :: type b  = true
org.gnome.shell.extensions.dash-to-dock :: multi-monitor :: type b  = false
org.gnome.shell.extensions.dash-to-dock :: preferred-monitor :: type i  = -1
org.gnome.shell.extensions.dash-to-dock :: pressure-threshold :: type d  = 100.0
org.gnome.shell.extensions.dash-to-dock :: require-pressure-to-show :: type b  = true
org.gnome.shell.extensions.dash-to-dock :: running-indicator-dominant-color :: type b  = false
org.gnome.shell.extensions.dash-to-dock :: running-indicator-style :: enum 'DEFAULT' 'DOTS' 'SQUARES' 'DASHES' 'SEGMENTED' 'SOLID' 'CILIORA' 'METRO'  = 'DOTS'
org.gnome.shell.extensions.dash-to-dock :: scroll-action :: enum 'do-nothing' 'cycle-windows' 'switch-workspace'  = 'switch-workspace'
org.gnome.shell.extensions.dash-to-dock :: scroll-switch-workspace :: type b  = true
org.gnome.shell.extensions.dash-to-dock :: shift-click-action :: enum 'skip' 'minim
```

* [Freon](https://extensions.gnome.org/extension/841/freon/)

```
gnomeshell-extension-manage --install --extension-id 841 --user
```

* [Multi-Monitors Add-on](https://extensions.gnome.org/extension/921/multi-monitors-add-on/)

```
gnomeshell-extension-manage --install --extension-id 921 --user
```

[[images/multi-monitor-settings.png]]

* [Sound Input & Output Device Chooser](https://extensions.gnome.org/extension/906/sound-output-device-chooser/)

```
gnomeshell-extension-manage --install --extension-id 906 --version 3.22 --user
```

* [User Themes](https://extensions.gnome.org/extension/19/user-themes/)

```
gnomeshell-extension-manage --install --extension-id 19 --user
```

### Links

[Where can I get a list of SCHEMA / PATH / KEY to use with gsettings?](https://askubuntu.com/questions/155305/where-can-i-get-a-list-of-schema-path-key-to-use-with-gsettings)

### Scripts

```bash
#!/bin/bash
# Gnome 3 can be customized from the command line via the gsettings command
# This script should help you to find what you're looking for by
# listing the ranges for all keys for each schema

for schema in $(gsettings list-schemas | sort)
do
    for key in $(gsettings list-keys $schema | sort)
    do
        value="$(gsettings range $schema $key | tr "\n" " ")"
        echo "$schema :: $key :: $value = $(gsettings get $schema $key 2> /dev/null)"
    done
done
```

