[[Home]] -> [[Developer Guide]] -> [[Unix and Linux Platform Guide]] ->

This document was last updated on February 11, 2021.

## CentOS/Fedora (33, 34), Ubuntu/Mint Linux (20.04.2 LTS) 

This setup works with OpenJDK. That is the main reason you might consider it instead of JetBrains IntelliJ IDEA, Eclipse IDE, NetBeans, or VSCode (They only work with the commercial Oracle JDK). NeoVim lacks support for Java refactoring.

This setup follows general advice from [Christian Chiarulli](https://www.chrisatmachine.com/Neovim/02-vim-general-settings/) and Java-specific advice from [Zignar](https://zignar.net/2019/11/21/setup-neovim-for-java-development/). 

However, we did not follow Zignar's advice about using eclipse.jdt.ls, as it would create a dependency on the Eclipse executable. 

We also included NERDTree in our setup to get a tree list of files in the project.

### Installation - CentOS/Fedora 

``` 
sudo snap install --classic nvim
``` 

### Installation - Ubuntu

Install required and recommended packages.

```shell
sudo apt install \
     curl \
     xsel \
     python3-pip \
     neovim 
``` 

#### Installation - FreeBSD 

```shell
pkg install python3 
pkg install py37-pip
``` 

#### Installation - all 

Make sure you have the latest pynvim.

```shell 
python3 -m pip install --user --upgrade pynvim
```

### Configuration 

Create some files for configuration settings.

```shell 
cd 
mkdir -p .config/nvim
touch .config/nvim/init.vim
mkdir -p .config/nvim/general 
touch .config/nvim/general/settings.vim
touch .config/nvim/general/paths.vim
```

#### autoload 

This setup uses vim-plug to install NeoVim plugins. Put the file vim.plug into ~/.config/nvim/autoload, and install plugin plug-vim there.  

Download vim.plug from the [vim-plug Github page](https://github.com/junegunn/vim-plug) and install vim-plug using Git: 

```shell 
cd ~/.config/nvim/autoload 
git clone https://github.com/junegunn/vim-plug 
``` 

#### init.vim 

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
Plug 'preservim/nerdtree'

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

#### settings.vim 

Contents of ~/.config/nvim/general/settings.vim for this setup: 

```shell
" set leader key
let g:mapleader = "\<Space>"

syntax enable                           " Enables syntax highlighing
set hidden                              " Required to keep multiple buffers open multiple buffers
set nowrap                              " Display long lines as just one line
set encoding=utf-8                      " The encoding displayed
set pumheight=10                        " Makes popup menu smaller
set fileencoding=utf-8                  " The encoding written to file
set ruler              			            " Show the cursor position all the time
set cmdheight=2                         " More space for displaying messages
set iskeyword+=-                      	" treat dash separated words as a word text object"
set mouse=a                             " Enable your mouse
set splitbelow                          " Horizontal splits will automatically be below
set splitright                          " Vertical splits will automatically be to the right
set t_Co=256                            " Support 256 colors
set conceallevel=0                      " So that I can see `` in markdown files
set tabstop=2                           " Insert 2 spaces for a tab
set shiftwidth=2                        " Change the number of space characters inserted for indentation
set smarttab                            " Makes tabbing smarter will realize you have 2 vs 4
set expandtab                           " Converts tabs to spaces
set smartindent                         " Makes indenting smart
set autoindent                          " Good auto indent
set laststatus=0                        " Always display the status line
set number                              " Line numbers
set cursorline                          " Enable highlighting of the current line
set background=dark                     " tell vim what the background color looks like
set showtabline=2                       " Always show tabs
set noshowmode                          " We don't need to see things like -- INSERT -- anymore
set nobackup                            " This is recommended by coc
set nowritebackup                       " This is recommended by coc
set updatetime=300                      " Faster completion
set timeoutlen=500                      " By default timeoutlen is 1000 ms
set formatoptions-=cro                  " Stop newline continution of comments
set clipboard=unnamedplus               " Copy paste between vim and everything else
"set autochdir                           " Your working directory will always be the same as your working directory

au! BufWritePost $MYVIMRC source %      " auto source when writing to init.vm alternatively you can run :source $MYVIMRC

" You can't stop me
cmap w!! w !sudo tee %
``` 

#### Key mappings 

Contents of ~/.config/nvim/keys/mappings.vim for this setup: 

```shell 
" Better nav for omnicomplete
inoremap <expr> <c-j> ("\<C-n>")
inoremap <expr> <c-k> ("\<C-p>")

" Use alt + hjkl to resize windows
nnoremap <M-j>    :resize -2<CR>
nnoremap <M-k>    :resize +2<CR>
nnoremap <M-h>    :vertical resize -2<CR>
nnoremap <M-l>    :vertical resize +2<CR>

" I hate escape more than anything else
inoremap jk <Esc>
inoremap kj <Esc>

" Easy CAPS
inoremap <c-u> <ESC>viwUi
nnoremap <c-u> viwU<Esc>

" TAB in general mode will move to text buffer
nnoremap <TAB> :bnext<CR>
" SHIFT-TAB will go back
nnoremap <S-TAB> :bprevious<CR>

" Alternate way to save
nnoremap <C-s> :w<CR>
" Alternate way to quit
nnoremap <C-Q> :wq!<CR>
" Use control-c instead of escape
nnoremap <C-c> <Esc>
" <TAB>: completion.
inoremap <expr><TAB> pumvisible() ? "\<C-n>" : "\<TAB>"

" Better tabbing
vnoremap < <gv
vnoremap > >gv

" Better window navigation
nnoremap <C-h> <C-w>h
nnoremap <C-j> <C-w>j
nnoremap <C-k> <C-w>k
nnoremap <C-l> <C-w>l

nnoremap <Leader>o o<Esc>^Da
nnoremap <Leader>O O<Esc>^Da
``` 
