[[Home]] -> [[Developer Guide]] ->

**IN PROGRESS - NOT VERIFIED** 

## Ubuntu Linux (20.04.2 LTS) 

This setup works with OpenJDK. That is the main reason you might consider it instead of JetBrains IntelliJ IDEA, Eclipse IDE, NetBeans, or VSCode (They only work with the commercial Oracle JDK). NeoVim lacks support for Java refactoring.

This setup follows general advice from [Christian Chiarulli](https://www.chrisatmachine.com/Neovim/02-vim-general-settings/) and Java-specific advice from [Zignar](https://zignar.net/2019/11/21/setup-neovim-for-java-development/).

### Installation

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

Contents of ~/.config/nvim/init.vim for this setup: 

```shell 
source $HOME/.config/nvim/general/settings.vim 
source $HOME/.config/nvim/keys/mappings.vim 

call plug#begin('~/.config/nvim/plugged')

Plug 'autozimu/LanguageClient-neovim', {
    \ 'branch': 'next',
    \ 'do': 'bash install.sh',
    \ }

" Multi-entry selection UI.
Plug 'junegunn/fzf'

" Autocompletion plugins

Plug 'ncm2/ncm2'
Plug 'roxma/nvim-yarp'

" enable ncm2 for all buffers
autocmd BufEnter * call ncm2#enable_for_buffer()

" IMPORTANT: :help Ncm2PopupOpen for more information
set completeopt=noinsert,menuone,noselect

" NOTE: you need to install completion sources to get completions. Check
" our wiki page for a list of sources: https://github.com/ncm2/ncm2/wiki
Plug 'ncm2/ncm2-bufword'
Plug 'ncm2/ncm2-path'
Plug 'ncm2/ncm2-bufword'
Plug 'ncm2/ncm2-path'
Plug 'ncm2/ncm2-tagprefix'
Plug 'ncm2/ncm2-ultisnips'
Plug 'ncm2/ncm2-markdown-subscope'
Plug 'ncm2/ncm2-rst-subscope'

autocmd BufEnter * call ncm2#enable_for_buffer()

let g:LanguageClient_autoStart = 1
" Use the location list instead of the quickfix list to show linter warnings
let g:LanguageClient_diagnosticsList = "Location"
let g:LanguageClient_rootMarkers = {
    \ 'java': ['.git']
    \ }
let g:LanguageClient_serverCommands = {
    \ 'java': ['java-lsp.sh']
    \ }
    
    
Plug 'vim-test/vim-test' 

nmap <silent> t<C-n> :TestNearest<CR>
nmap <silent> t<C-f> :TestFile<CR>
nmap <silent> t<C-s> :TestSuite<CR>
nmap <silent> t<C-l> :TestLast<CR>
nmap <silent> t<C-g> :TestVisit<CR>

let test#strategy = "neovim"
let test#java#runner = 'gradletest'

if filereadable("./gradlew")
    let test#java#runner = 'gradletest'
    let test#java#gradletest#executable = './gradlew test'
endif
```

