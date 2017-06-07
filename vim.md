## vundle管理插件
>地址 https://github.com/VundleVim/Vundle.vim

安装步骤:  
1 git clone https://github.com/VundleVim/Vundle.vim.git ~/.vim/bundle/Vundle.vim  
2 配置vimrc  
```
set nocompatible               " be iMproved
filetype off                   " required!
set rtp+=~/.vim/bundle/Vundle.vim/
call vundle#rc()
" let Vundle manage Vundle required! 
Bundle 'VundleVim/Vundle.vim'
" Plugin List
" Plugin 'ctrlp.vim'
" All of your Plugins must be added before the following line
filetype plugin indent on    " reqiored
" }
```

3 vim中执行:PluginInstall或者命令行中执行：vim +PluginInstall +qall

>常用插件:  
>Plugin 'AutoComplPop' # 自动补全
>Plugin 'ctrlp.vim'    # 文件搜索  
>Plugin 'The-NERD-tree' # 目录树  
>Plugin 'Auto-Pairs'    # 括号匹配  
>Plugin 'https://github.com/Lokaltog/vim-powerline.git' # 状态栏  
>Plugin 'mattn/emmet-vim'  # html 插件
>Plugin 'scrooloose/nerdcommenter' # 注释插件

## 常用插件用法
### Plugin 'scrooloose/nerdcommenter'  注释插件
```
<leader>cc   # 注释当前行或选择行   类似效果 <leader>cn  <leader>cs <leader>cy
<leader>cu   # 解除注释
<leader>c<space>  # 注释非注释切换  类似效果 <leader>ci
```

##  vim常用配置
> 文件位置~/.vimrc
```
set nocompatible               " be iMproved
filetype off                   " required!
set rtp+=~/.vim/bundle/Vundle.vim/
call vundle#rc()
" let Vundle manage Vundle required! 
Bundle 'VundleVim/Vundle.vim'
"Plugin
" Plugin 'nsf/gocode', {'rtp': 'vim/'}
" Plugin 'fatih/vim-go'
Plugin 'Auto-Pairs'
Plugin 'buflist'
Plugin 'EasyGrep'
Plugin 'The-NERD-tree'
Plugin 'https://github.com/Lokaltog/vim-powerline.git'
Plugin 'AutoComplPop'
Plugin 'ctrlp.vim'
" All of your Plugins must be added before the following line
filetype plugin indent on    " reqiored
" }

"powerline
set laststatus=2
set t_Co=256
let g:Powerline_symbols='unicode'
set encoding=utf8
let g:Powerline_stl_path_style = 'relative'

"myself config {
au BufNewFile,BufRead *.npl setf lua

let mapleader=";"
let maplcoalleader="\\"
"edit and affect the config file .vimrc
nnoremap <leader>ev :vsplit ~/.vimrc<cr>
nnoremap <leader>sv :source ~/.vimrc<cr>
"inoremap <c-h> <left>
inoremap <c-l> <right>
inoremap <c-j> <down>
inoremap <c-k> <up>
"indent
augroup filetype_vim
    autocmd!
    autocmd filetype vim set foldmethod=marker
augroup END 
"line number
set nu
"set tab width
set pastetoggle=<F2>
"set nowrap
set encoding=utf-8     ""Vim 的内部编码
set termencoding=utf-8 "Vim 在与屏幕/键盘交互时使用的编码(取决于实际的终端的设定)
set fileencoding=utf-8 "Vim 当前编辑的文件在存储时的编码
set fileencodings=ucs-bom,utf-8,gbk,default,latin1 "Vim 打开文件时的尝试使用的编码
set tabstop=4
set softtabstop=4
set shiftwidth=4
set showtabline=1
"plugin shoutcut
map <leader>vi :PluginInstall<cr>
map <leader>ps :NERDTree<cr>
"}

set completeopt=longest,menu,preview
```

## TODO
- 字典补全