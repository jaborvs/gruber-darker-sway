# Gruber Darker for sway

A [Gruber Darker](https://github.com/blazkowolf/gruber-darker.nvim) colour theme for the [sway](https://swaywm.org) window manager. It sets the window border colours and defines the palette as variables, so the rest of your config can use it.

- The focused window has a yellow (`#ffdd33`) border, as the cursor in Neovim.
- Other windows have a `#453d41` border and dimmed titles.
- Urgent windows turn red (`#f43841`).

## Install

```sh
mkdir -p ~/.config/sway/themes
curl -fsSL https://raw.githubusercontent.com/jaborvs/gruber-darker-sway/main/gruber-darker.conf \
  -o ~/.config/sway/themes/gruber-darker.conf
```

Then include it in `~/.config/sway/config`, before any line that uses the variables, and remove your own `client.*` colour lines:

```
include ~/.config/sway/themes/gruber-darker.conf
```

Run `sway -C` to validate the config, then `swaymsg reload`.

## Variables

| Variable | Hex | Use |
|---|---|---|
| `$gd_bg` | `#181818` | background |
| `$gd_bg_alt` | `#282828` | title bars |
| `$gd_border` | `#453d41` | unfocused borders |
| `$gd_fg` | `#e4e4e4` | text |
| `$gd_muted` | `#565f73` | unfocused titles |
| `$gd_accent` | `#ffdd33` | focused border |
| `$gd_red` | `#f43841` | urgent |

For example, swaybar colours:

```
bar {
    colors {
        statusline $gd_fg
        background $gd_bg
        focused_workspace  $gd_accent $gd_accent $gd_bg
        inactive_workspace $gd_bg     $gd_bg     $gd_fg
        urgent_workspace   $gd_red    $gd_red    $gd_bg
    }
}
```

## Related

- [gruber-darker-foot](https://github.com/jaborvs/gruber-darker-foot): the terminal.
- [gruber-darker-waybar](https://github.com/jaborvs/gruber-darker-waybar): Waybar.
- [gruber-darker-omp](https://github.com/jaborvs/gruber-darker-omp): the omp coding agent.
- [gruber-minimal-obsidian](https://github.com/jaborvs/gruber-minimal-obsidian): a minimal Obsidian theme.
- [gruber-darker-mako](https://github.com/jaborvs/gruber-darker-mako): the same palette for mako notifications.
- [gruber-darker-rofi](https://github.com/jaborvs/gruber-darker-rofi): the same palette for the rofi launcher.
- [gruber-darker-swaylock](https://github.com/jaborvs/gruber-darker-swaylock): the same palette for the swaylock-effects lock screen.
- [gruber-darker-minimal](https://github.com/jaborvs/gruber-darker-minimal): the same palette for the minimal zsh prompt.

## Credits

The palette comes from [blazkowolf/gruber-darker.nvim](https://github.com/blazkowolf/gruber-darker.nvim), based on the Emacs theme by Jason Blevins and its update by rexim. MIT licence.
