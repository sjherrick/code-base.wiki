# .vimrc

```
" Basic Setup
set nocompatible

" enable syntax and plugins (for netrw)
syntax enable
filetype plugin on
set relativenumber

" trying this to autoclose brackets n shit
inoremap {<CR> {<CR>}<Esc>ko<tab>
inoremap [<CR> [<CR>]<Esc>ko<tab>
inoremap (<CR> (<CR>)<Esc>ko<tab>
""""""""""""""""""""""
" How to do 90% of What Plugins Do (With Just Vim) Youtube
""""""""""""""""""""""

" FINDING FILES: 

" Search down into subfolders
" Provides tab-completion for all file-related tasks
set path+=**

" Display all matching files when we tab complete
set wildmenu

" TAG JUMPING:
"
" Create the 'tags' file
command! MakeTags !ctags -R .

""""""""""""""""""""""
" Line
""""""""""""""""""""""
" show line numbers
set number

""""""""""""""""""""""
" Indents
""""""""""""""""""""""
" replace tabs with spaces
set expandtab
" 1 tab = 2 spaces
set tabstop=4 shiftwidth=4

" when deleting whitespace at the beginning of a line, delete
" 1 tab worth of spaces
set smarttab

" when creating a new line, copy the indentation from the line above
set autoindent

""""""""""""""""""""""
" Search
""""""""""""""""""""""
" Ignore case when searching
set ignorecase
set smartcase

" highlight search results
set hlsearch

"highlight all pattern matches
set incsearch

""""""""""""""""""""""
" Mix
""""""""""""""""""""""
" show the matching brackets
set showmatch

"highlight the current line
set cursorline

" make backspace work
set backspace=indent,eol,start
```

# Scriptnames
```
  1: /usr/share/vim/vimrc
  2: /usr/share/vim/vim82/debian.vim
  3: /usr/share/vim/vim82/syntax/syntax.vim
  4: /usr/share/vim/vim82/syntax/synload.vim
  5: /usr/share/vim/vim82/syntax/syncolor.vim
  6: /usr/share/vim/vim82/filetype.vim
  7: ~/.vimrc
  8: /usr/share/vim/vim82/syntax/nosyntax.vim
  9: /usr/share/vim/vim82/ftplugin.vim
 10: /usr/share/vim/vim82/plugin/getscriptPlugin.vim
 11: /usr/share/vim/vim82/plugin/gzip.vim
 12: /usr/share/vim/vim82/plugin/logiPat.vim
 13: /usr/share/vim/vim82/plugin/manpager.vim
 14: /usr/share/vim/vim82/plugin/matchparen.vim
 15: /usr/share/vim/vim82/plugin/netrwPlugin.vim
 16: /usr/share/vim/vim82/plugin/rrhelper.vim
 17: /usr/share/vim/vim82/plugin/spellfile.vim
 18: /usr/share/vim/vim82/plugin/tarPlugin.vim
 19: /usr/share/vim/vim82/plugin/tohtml.vim
 20: /usr/share/vim/vim82/plugin/vimballPlugin.vim
 21: /usr/share/vim/vim82/plugin/zipPlugin.vim
 22: ~/.vim/pack/flavors/start/kana_vim-textobj-indent/plugin/texto
bj/indent.vim
 23: ~/.vim/pack/flavors/start/kana_vim-textobj-user/autoload/texto
bj/user.vim
 24: ~/.vim/pack/tpope/start/commentary/plugin/commentary.vim
 25: ~/.vim/pack/tpope/start/surround/plugin/surround.vim
```