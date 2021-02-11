Welcome to the paq-nvim wiki!

This wiki can be used to show things you can do with Lua and Neovim to extend Paq's functionality,
and also things that aren't strictly related to the usage of Paq,
and therefore aren't included in the main docs (`:h paq-nvim`).



## How-tos

* [Update packages automatically and periodically](Automatic-updates)
* [Migrating from other package managers](Migration)



## QA

> What's the difference between a package and a plugin?

A Vim package can contain one or more plugins. This isn't very common, so you can ignore the distinction.
Paq and related docs use the term _package_ to emphasize that it is using the built-in packages feature.



## Around the Web

- [Neovim 0.5 features and the switch to init.lua](https://oroques.dev/notes/neovim-init/)
- [Configuring Neovim using Lua](https://icyphox.sh/blog/nvim-lua/)



## Related Projects

* [Comparison with Packer.nvim](Comparisons)

Looking for Neovim plugins? [awesome-neovim](https://github.com/rockerBOO/awesome-neovim)
has a growing list of plugins that use Neovim specific features.



## TODOs
- Add section on lazy loading using autocmds (when [Lua autocmds](https://github.com/neovim/neovim/pull/12378) gets merged)
