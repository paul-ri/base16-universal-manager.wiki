Multiple applications can use the same template by using the `template` option.

Example of configuration for using a template multiple times:
```yaml
vim:
  enabled: true
  files:
    default:
      path: ~/.vim/colors/base16.vim
      mode: rewrite

neovim:
  enabled: true
  template: vim
  files:
    default:
      path: ~/.config/nvim/colors/base16.vim
      mode: rewrite
```
