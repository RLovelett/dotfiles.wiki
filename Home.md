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
[ -d /usr/share/fonts/opentype ] || sudo mkdir /usr/share/fonts/opentype
sudo git clone --depth 1 --branch release https://github.com/adobe-fonts/source-sans-pro.git /usr/share/font/opentype/ssp
sudo git clone --depth 1 --branch release https://github.com/adobe-fonts/source-code-pro.git /usr/share/font/opentype/scp
sudo fc-cache -f -v
gsettings set org.gnome.desktop.interface document-font-name "Source Sans Pro 11"
gsettings set org.gnome.desktop.interface font-name "Source Sans Pro 11"
gsettings set org.gnome.desktop.interface monospace-font-name "Source Code Pro for Powerline 13"
gsettings set org.gnome.desktop.wm.preferences titlebar-font "Source Sans Pro Semi-Bold 11"
```

### Links

[Where can I get a list of SCHEMA / PATH / KEY to use with gsettings?](https://askubuntu.com/questions/155305/where-can-i-get-a-list-of-schema-path-key-to-use-with-gsettings)

