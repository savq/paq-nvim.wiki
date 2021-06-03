## Comparison to other package managers

Paq is very limited in scope. If you think Paq doesn't have all the features
you need or if you need Vim 8 compatibility, consider trying other package
managers.

There are many Neovim package managers out there. For brevity's sake, Only the
two most commonly used Neovim package managers are listed here.


## Packer.nvim

[Packer.nvim](https://github.com/wbthomason/packer.nvim) is another package
manager written in Lua. It provides extensive configuration options for lazy
loading, dependency management, and many other features that are seldom found
in other (Neo)vim package managers.

Packer uses Lua to add better package management features, whereas Paq is more
about removing the cruft from previous Vim package managers.

Another —more concrete— difference is that Paq works with Neovim 0.4 (stable),
while Packer requires Neovim 0.5.

If you only use your package manager for cloning things from GitHub, both Paq
and Packer will work fine. If you need specific configuration options, Packer
is a better alternative for you.


## Vim-plug

[Vim-plug](https://github.com/junegunn/vim-plug) has been the most popular Vim
8 manager for a while. Paq was inspired by Vim-plug but _feature parity is not
an objective._ In fact, one of the original motivations for writing Paq was the
fact that Vim-plug provides too many ways to do certain operations. Vim-plug
has five different ways to do concurrent installs, that might or might not work
depending on your Vim version. Paq has only one that is _always_ supported by
Neovim.

If you need Vim 8 compatibility, or if you don't want to write your
configuration in Lua, Vim-plug is a better alternative for you.

### Migrating from Vim-plug

Vim-plug puts packages in it's own custom directory, you can see where calling:
```vim
    :echo stdpath('data') .. '/plugged'
```
If you have a lot of packages, you can move them manually. Both Vim-plug and
Paq handle packages as git repositories, so there shouldn't be any issues.
You will have to split your packages into the `start` and `opt` directories,
Paq can't do that for you. See `:h paq-directory` and `:h packages` for more
information.

In your config, what you would write in a Vim-script file like this:
```vim
    " VimL + Plug
    call plug#begin('~/.vim/plugged')

    Plug 'neoclide/coc.nvim', {'branch':'release'}

    call plug#end()
```

Would be written in a lua file like this:
```lua
    -- Lua + Paq
    require'paq-nvim' {
        'paq-nvim';
        {'neoclide/coc.nvim', branch='release'};
    }
```

Note that Paq takes a single list instead of multiple `Plug` calls,
braces also enclose the name of the repository,
options use an equals sign instead of a colon,
and the keys don't need quotes.
