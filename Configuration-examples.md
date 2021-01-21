#### alacritty
- Repo: https://github.com/aaron-williamson/base16-alacritty


Example configuration:

```yaml
alacritty:
  enabled: true
  files:
    default:
      path: ~/.config/alacritty/alacritty.yml
      mode: replace
      start_marker: "# <<<<<<<<<<"
      end_marker: "# >>>>>>>>>>"
```

Replace the theme definition in the Alacritty config file by:

```
# <<<<<<<<<<
# >>>>>>>>>>
```

#### binary-ninja
- Repo: TODO

Example configuration:
```

//TODO

```
#### blink
- Repo: TODO

Example configuration:
```

//TODO

```
#### c_header
- Repo: TODO

Example configuration:
```

//TODO

```
#### concfg
- Repo: TODO

Example configuration:
```

//TODO

```
#### conemu
- Repo: TODO

Example configuration:
```

//TODO

```
#### console2
- Repo: TODO

Example configuration:
```

//TODO

```
#### crosh
- Repo: TODO

Example configuration:
```

//TODO

```
#### dunst
- Repo: TODO

Example configuration:
```

//TODO

```
#### emacs
- Repo: TODO

Example configuration:
```

//TODO

```
#### fzf
- Repo: https://github.com/fnune/base16-fzf

Example configuration:
```yaml
fzf:
  enabled: true
  files:
    default:
      path: ~/.fzf-base16.sh
      mode: rewrite
```
Then add the line `source $HOME/.fzf-base16.sh` to your bash, zsh, etc.

#### gnome-terminal
- Repo: TODO

Example configuration:
```

//TODO

```
#### godot
- Repo: TODO

Example configuration:
```

//TODO

```
#### gtk2
- Repo: TODO

Example configuration:
```

//TODO

```
#### highlight
- Repo: TODO

Example configuration:
```

//TODO

```
#### html-preview
- Repo: TODO

Example configuration:
```

//TODO

```
#### i3
- Repo: TODO

Example configuration:
```

//TODO

```
#### i3status-rust
- Repo: TODO

Example configuration:
```

//TODO

```
#### iterm2
- Repo: TODO

Example configuration:
```

//TODO

```
#### jetbrains
- Repo: TODO

Example configuration:
```

//TODO

```
#### joe
- Repo: TODO

Example configuration:
```

//TODO

```
#### kakoune
- Repo: TODO

Example configuration:
```

//TODO

```
#### kitty
- Repo: https://github.com/kdrag0n/base16-kitty

Example configuration:
```yaml
kitty:
  enabled: true
  files:
    default:
      path: ~/.config/kitty/kitty.conf
      mode: replace
      start_marker: "# <<<<<<<<<<"
      end_marker: "# >>>>>>>>>>"
```

Replace the theme defition in the Kitty config file with:
```
# <<<<<<<<<<
# >>>>>>>>>>
```

#### konsole
- Repo: https://github.com/cskeeters/base16-konsole

Example configuration:
```yaml
konsole:
  enabled: true
  files:
    default:
      path: ~/.local/share/konsole/base16.colorscheme
      mode: rewrite
```

Then select the theme under appearance in profile settings.

#### mintty
- Repo: TODO

Example configuration:
```

//TODO

```
#### monodevelop
- Repo: TODO

Example configuration:
```

//TODO

```
#### prism
- Repo: TODO

Example configuration:
```

//TODO

```
#### prompt-toolkit
- Repo: TODO

Example configuration:
```

//TODO

```
#### putty
- Repo: TODO

Example configuration:
```

//TODO

```
#### pygments
- Repo: TODO

Example configuration:
```

//TODO

```
#### pywal
- Repo: TODO

Example configuration:
```

//TODO

```
#### qtcreator
- Repo: TODO

Example configuration:
```

//TODO

```
#### qutebrowser
- Repo: https://github.com/theova/base16-qutebrowser

Example configuration:

```yaml
qutebrowser:
  enabled: true
  files:
    default:
    path: ~/.config/qutebrowser/theme.py
    mode: rewrite
```

Example qutebrowser configuration:

```python
config.source('theme.py')
```

#### radare2
- Repo: TODO

Example configuration:
```

//TODO

```
#### rofi
- Repo: TODO

Example configuration:
```

//TODO

```
#### shell
- Repo: TODO

Example configuration:
```

//TODO

```
#### scide
- Repo: TODO

Example configuration:
```

//TODO

```
#### st
- Repo: TODO

Example configuration:
```

//TODO

```
#### stumpwm
- Repo: TODO

Example configuration:
```

//TODO

```
#### styles
- Repo: TODO

Example configuration:
```

//TODO

```

#### sway
- Repo: https://github.com/rkubosz/base16-sway

Example configuration:
```yaml
sway:
  enabled: true
  hook: swaymsg reload
  files:
    colors:
      path: ~/.config/sway/theme.conf
      mode: rewrite
```

Add into sway config:
```
include theme.conf

# Basic color configuration using the Base16 variables for windows and borders.
# Property Name         Border  BG      Text    Indicator Child Border
client.focused          $base05 $base0D $base00 $base0D $base0D
client.focused_inactive $base01 $base01 $base05 $base03 $base01
client.unfocused        $base01 $base00 $base05 $base01 $base01
client.urgent           $base08 $base08 $base00 $base08 $base08
client.placeholder      $base00 $base00 $base05 $base00 $base00
client.background       $base07
```

If you use statusbar, add the following into the bar section:
```
colors {
    background $base00
    separator  $base01
    statusline $base04

    # State             Border  BG      Text
    focused_workspace   $base05 $base0D $base00
    active_workspace    $base05 $base03 $base00
    inactive_workspace  $base03 $base01 $base05
    urgent_workspace    $base08 $base08 $base00
    binding_mode        $base00 $base0A $base00
}
```

#### telegram-desktop
- Repo: TODO

Example configuration:
```

//TODO

```
#### termite
- Repo: TODO

Example configuration:
```

//TODO

```
#### termux
- Repo: TODO

Example configuration:
```

//TODO

```
#### textmate
- Repo: TODO

Example configuration:
```

//TODO

```
#### tmux
- Repo: TODO

Example configuration:
```

//TODO

```
#### tilix
- Repo: TODO

Example configuration:
```

//TODO

```
#### vim
- Repo: https://github.com/chriskempson/base16-vim

Example configuration:
```
vim:
  enabled: true
  files:
    default:
      path: ~/.vim/colors/base16.vim
      mode: rewrite
```

Then add `colorscheme base16` to your vim config

#### vis
- Repo: TODO

Example configuration:
```

//TODO

```
#### vscode
- Repo: TODO

Example configuration:
```

//TODO

```
#### windows-command-prompt
- Repo: TODO

Example configuration:
```

//TODO

```
#### xcode
- Repo: TODO

Example configuration:
```

//TODO

```
#### xfce4-terminal
- Repo: TODO

Example configuration:
```

//TODO

```
#### xresources
- Repo: TODO

Example configuration:
```

//TODO

```
#### xshell
- Repo: TODO

Example configuration:
```

//TODO

```
#### zathura
- Repo: https://github.com/HaoZeke/base16-zathura

Example configuration:
```yaml
zathura:
  enabled: true
  files:
    default:
      path: ~/.config/zathura/zathurarc
      mode: replace
      start_marker: "# <<<<<<<<<<"
      end_marker: "# >>>>>>>>>>"
```

Add these lines to your zathurarc file:

```
# <<<<<<<<<<
# >>>>>>>>>>
```

If you want to use the recolor options then you will have to replace `default`
with `recolor` in the config.
