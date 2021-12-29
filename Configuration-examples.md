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
```yaml

//TODO

```
#### blink
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### c_header
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### concfg
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### conemu
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### console2
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### crosh
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### dunst
- Repo: https://github.com/khamer/base16-dunst

Example configuration:
```yaml
dunst:
  enabled: true
  files:
    default:
      path: ~/.config/dunst/dunstrc
      mode: replace
      start_marker: "# <<<<<<<<<<"
      end_marker: "# >>>>>>>>>>"
```
#### emacs
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### foot
- Repo: https://codeberg.org/dnkl/foot

Example configuration:
```yaml
foot:
  enabled: true
  files:
    default-256:
      path: ~/.config/foot/foot.ini
      mode: replace
      start_marker: "# <<<<<<<<<<"
      end_marker: "# >>>>>>>>>>"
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
```yaml

//TODO

```
#### godot
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### gtk2
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### highlight
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### html-preview
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### i3
- Repo: https://github.com/khamer/base16-i3

Example configuration:
```yaml
i3:
  enabled: true
  hook: i3-msg 'restart'
  files:
    default:
      path: ~/.config/i3/config
      mode: replace
      start_marker: "# <<<<<<<<<<"
      end_marker: "# >>>>>>>>>>"
```
i3 cannot include files, the colors have to be set in the main configuration file.
#### i3status-rust
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### iterm2
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### jetbrains
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### joe
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### kakoune
- Repo: TODO

Example configuration:
```yaml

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

#### mako
- Repo: https://github.com/Eluminae/base16-mako

Example configuration:
```yaml
mako:
  enabled: true
  hook: makoctl reload
  files:
    default:
      path: ~/.config/mako/config
      mode: replace
      start_marker: "# <<<<<<<<<<"
      end_marker: "# >>>>>>>>>>"
```
#### mintty
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### monodevelop
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### prism
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### prompt-toolkit
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### putty
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### pygments
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### pywal
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### qtcreator
- Repo: TODO

Example configuration:
```yaml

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
```yaml

//TODO

```
#### rofi
- Repo: https://gitlab.com/0xdec/base16-rofi

Example configuration:
```yaml
rofi:
  enabled: true
  files:
    default:
      path: ~/.config/rofi/base16-theme.rasi
      mode: rewrite
```
In the `~/.config/rofi/config.rasi` file, add:
```
configuration {
  # Your config
}
@theme "~/.config/rofi/base16-theme.rasi"
```
#### shell
- Repo: https://github.com/chriskempson/base16-shell

Example configuration:
```yaml
shell:
  enabled: true
  files:
    default:
      path: ~/.base16_theme
      mode: rewrite
```
For bash: in `~/.bashrc`, add:
```bash
[ -f ~/.base16_theme ] && . ~/.base16_theme
```
If you use the fish shell: in `~/.config/fish/config.fish`, add:
```fish
if status --is-interactive; and status --is-login
    [ -f ~/.base16_theme ] && eval sh '"'(realpath ~/.base16_theme)'"'
end
```
#### scide
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### st
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### stumpwm
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### styles
- Repo: TODO

Example configuration:
```yaml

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
```yaml

//TODO

```
#### termite
- Repo: https://github.com/khamer/base16-termite

Example configuration:
```yaml
termite:
  enabled: true
  hook: killall -USR1 termite
  files:
    default:
      path: ~/.config/termite/config
      mode: replace
      start_marker: "# <<<<<<<<<<"
      end_marker: "# >>>>>>>>>>"
```
#### termux
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### textmate
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### tmux
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### tilix
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### vim
- Repo: https://github.com/chriskempson/base16-vim

Example configuration:
```yaml
vim:
  enabled: true
  files:
    default:
      path: ~/.vim/colors/base16.vim
      mode: replace
        start_marker: '" <<<<<<<<<<'
        end_marker: '" >>>>>>>>>>'
```

Then:
* Add `colorscheme base16` to your vim config. Also add `let base16colorspace=256` before calling the colorscheme command if [you have a 256 colorspace](https://github.com/chriskempson/base16-vim#256-colorspace).
* Create a `~/.vim/colors/base16.vim` file with the base16-universal-manager markers and the following command at the end of the file: `let g:colors_name="base16"`.

#### vis
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### vscode
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### windows-command-prompt
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### wofi
- Repo: https://git.sr.ht/~knezi/base16-wofi

Example configuration:
```yaml
wofi:
  enabled: true
  files:
    default:
      path: ~/.config/wofi/style.css
      mode: rewrite
```
The configuration folder must exist first: `mkdir -p ~/.config/wofi`
#### xcode
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### xfce4-terminal
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### xresources
- Repo: https://github.com/pinpox/base16-xresources

Example configuration:
```yaml
xresources:
  enabled: true
  # Replace <username> with your username. '~/' doesn't work here
  hook: xrdb -load /home/<username>/.Xresources
  files:
    default:
      path: ~/.Xresources.d/colors
      mode: rewrite
```
#### xshell
- Repo: TODO

Example configuration:
```yaml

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
