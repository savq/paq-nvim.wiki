Paq was written for Nvim users who use Lua as their configuration language,
and prefer simple packages that extend, rather than replace, Nvim's features.
Currently, the author is not aware of any package manager smaller than Paq.

If you need backwards compatibility with Vim, consider using another package
manager. Minpac for Vim8 or Vim-plug for Vim7.


## Vim-plug

Vim-plug puts packages in it's own custom directory, you can see where calling:
```
    :echo stdpath('data') .. '/plugged'
```
If you have a lot of packages, you can move them manually. Both Vim-plug and
Paq handle packages as git repositories, so there shouldn't be any issues.
You will have to split your packages into the `start` and `opt` directories,
Paq can't do that for you. See `:h paq-directory` and `:h packages` for more
information.

Paq's syntax is heavily inspired by Vim-plug's, so what you would write in a
VimL file like this:
```
    " VimL + Plug
    call plug#begin('~/.vim/plugged')

    Plug 'neoclide/coc.nvim', {'branch':'release'}

    call plug#end()
```
Would be written in a lua file like this:
```
    -- Lua + Paq
    vim.cmd['packadd paq-nvim']
    local paq = require'paq-nvim'.paq
    paq {'paq-nvim', opt=true}

    paq {'neoclide/coc.nvim', branch='release'}
```
Note that braces also enclose the name of the repository, options use an equals
sign instead of a colon, and the keys don't need quotes.


## Minpac

Minpac also uses the packages feature (see `:h packages`),
so migrating from Minpac to Paq should be straightforward.
Assuming all your Minpac packages are in `pack/minpac`,
you can just rename the directory to `paqs`, like so:
```
    $ cd ~/.local/share/nvim/site/pack
    $ mv minpac paqs
```
What you write in your VimL configuration:
```
    " vimL + minpac
    packadd minpac
    call minpac#init()

    call minpac#add('lervag/vimtex', {'type': 'opt'})
```
Would be written in Lua like:
```
    -- Lua + Paq
    vim.cmd'packadd paq-nvim'
    local paq = require'paq-nvim'.paq

    paq {'lervag/vimtex', opt=true}
```

