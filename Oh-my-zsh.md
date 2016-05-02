# Install oh-my-zsh
First make sure zsh is installed
```bash
sudo apt-get install zsh
```
Then follow this [link](https://github.com/robbyrussell/oh-my-zsh) to install oh-my-zsh with git plugin

# Install missing font and change theme

```bash
cd
wget https://github.com/powerline/powerline/raw/develop/font/PowerlineSymbols.otf
wget https://github.com/powerline/powerline/raw/develop/font/10-powerline-symbols.conf
mkdir ~/.fonts
mv PowerlineSymbols.otf ~/.fonts/
mkdir -p .config/fontconfig/conf.d #if directory doesn't exists
fc-cache -vf ~/.fonts/
mv 10-powerline-symbols.conf ~/.config/fontconfig/conf.d/
```

### Configure ZSH
atom ~/.zshrc  
Change [ZSH_THEME="robbyrussell"] to [ZSH_THEME="agnoster"]