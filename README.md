# ZSH-Customization

## Install Zsh Shell
To install the Zsh shell, run the following command:
```bash
sudo apt install zsh*
```
## Set Zsh as the Default Shell
```bash
chsh -s $(which zsh)
```
## Install Oh My Zsh
```bash
sh -c "$(wget https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh -O -)"
```
## Theme Favorite
```bash
gnzh, duellj, darkblood, gnzh, robbyrussell, agnoster
```

## Customization plugins
```bash
plugins=(git zsh-autosuggestions zsh-syntax-highlighting zsh-history-substring-search you-should-use auto-notify eza grc sudo colorize)
```

## Plugins Usefull:

* git
* zsh-autosuggestions
* zsh-syntax-highlighting
* zsh-history-substring-search
* you-should-use
* auto-notify
* eza
* grc
* colorize

### zsh-autosuggestions
https://github.com/zsh-users/zsh-autosuggestions

```bash
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
```

### zsh-syntax-highlighting
https://github.com/zsh-users/zsh-syntax-highlighting

```bash
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
```

### zsh-history-substring-search
https://github.com/zsh-users/zsh-history-substring-search

```bash
 git clone https://github.com/zsh-users/zsh-history-substring-search ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-history-substring-search
```
```
# history substring search options
bindkey '^[[A' history-substring-search-up
bindkey '^[[B' history-substring-search-down
```
### you-should-use
https://github.com/MichaelAquilina/zsh-you-should-use

```bash
git clone https://github.com/MichaelAquilina/zsh-you-should-use.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/you-should-use
```

### eza
https://github.com/eza-community/eza

```bash
sudo apt install eza
```

### grc
https://github.com/garabik/grc

```bash
sudo apt install grc
```

### colorize
https://github.com/ogham/exa

```bash
sudo apt install exa
```
```
ZSH_COLORIZE_STYLE="colorful"
```

