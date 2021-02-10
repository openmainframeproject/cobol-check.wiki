[[Home]] -> [[Developer Guide]] ->

**IN PROGRESS - NOT VERIFIED** 

## Ubuntu Linux (20.04.2 LTS) 

This setup follows general advice from [Christian Chiarulli](https://www.chrisatmachine.com/Neovim/02-vim-general-settings/) and Java-specific advice from [Zignar](https://zignar.net/2019/11/21/setup-neovim-for-java-development/).

Install required and recommended packages.

```shell
sudo apt install \
     curl \
     xsel \
     python3-pip \
     neovim 
``` 

Make sure you have the latest pynvim.

```shell 
python3 -m pip install --user --upgrade pynvim
```

Create some files for configuration settings.

```shell 
cd 
mkdir -p .config/nvim
touch .config/nvim/init.vim
mkdir -p .config/nvim/general 
touch .config/nvim/general/settings.vim
touch .config/nvim/general/paths.vim
```


