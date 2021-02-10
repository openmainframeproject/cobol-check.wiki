[[Home]] -> [[Developer Guide]] ->

**IN PROGRESS - NOT VERIFIED** 

## Ubuntu Linux (20.04.2 LTS) 

This setup follows advice from [Christian Chiarulli](https://www.chrisatmachine.com/Neovim/02-vim-general-settings/).

Install required and recommended packages.

```shell
sudo apt install \
     curl \
     xsel \
     python3-pip \
     neovim 
``` 

After installing python3-pip, see if it installed pynvim as well.

```shell 
pip3 list | grep pynvim
```

If pynvim is not installed, install it. 

```shell 
pip3 install pynvim 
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


