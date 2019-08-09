# macOS Mojave

1. `sudo` without password
2. ZSH
3. Antigen
4. Fonts
6. iTerm2

## 1. `sudo` without password

```bash
## Allow rlovelett to run ALL commands without a password
$ echo "$USER ALL=(ALL) NOPASSWD:ALL" | sudo EDITOR='tee -a' visudo
```

## 2. ZSH

```bash
$ chsh -s /bin/zsh
```

## 3. Antigen

```bash
$ cd $HOME
$ git clone https://github.com/zsh-users/antigen.git .antigen
```

## 4. Fonts

```bash
$ git clone --depth 1 --branch master https://github.com/powerline/fonts.git $HOME/Source/powerline
$ $HOME/Source/powerline/install.sh

$ git clone --depth 1 --branch release https://github.com/adobe-fonts/source-sans-pro.git $HOME/Source/source-sans-pro
$ cp $HOME/Source/source-sans-pro/TTF/*.ttf $HOME/Library/Fonts

$ git clone --depth 1 --branch release https://github.com/adobe-fonts/source-code-pro.git $HOME/Source/source-code-pro
$ cp $HOME/Source/source-code-pro/TTF/*.ttf $HOME/Library/Fonts
```