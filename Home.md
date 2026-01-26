Medius create a window (or surface, in wayland term) on [top shell layer](https://wayland.app/protocols/wlr-layer-shell-unstable-v1) and you should `anchor` the surface on either side of output (the screen).  If two orthogonal edges are specified (e.g. `top left`), then the anchor point will be the intersection of the edges (e.g. the top left corner of the output); otherwise the anchor point will be centered on that edge, or in the center if none is specified. If your compositor doesn't support `wlr-layer-shell` the behaviour is undefined, probably they will be rendered as regular window.

Config file can be supplied via command line parameter `--config` or `-c` followed by a file name or absolute path of a file. If this parameter absent, medius assume file named `config.kdl`, and retry with file name `config` if failed. If no absolute path supplied, medius will try to find said config file in order:
1. $MEDIUS_CONFIG_DIR
2. $XDG_CONFIG_HOME/medius/
3. $HOME/.config/medius/
4. $HOME/medius/
5. /etc/xdg/medius/
6. ./resources/

Config file is written in [KDL](https://kdl.dev/) format but medius extend functionalities by supporting `include` key in config file. File content will included into main config at line which `include` key mentioned. Included file may be an absolute path to a file or a file name. When only file name supplied, medius will try to find that file using search path mentioned above.

## Main Configuration Properties

- anchor
    - Possible value are `left` `right` `top` `bottom`
    - Anchors surface along edges
    - Multiple values are allowed to make surface anchored to corner, or along the edge

- rows
    - Container of one or more [RowItem](#rowitem).
    - Each [RowItem](#rowitem) stacked vertically in main window

- width
    - Main window request this width to compositor as minimum width
    - Has default value of `150`

- margin
    - This is margin space between window (surface) edge and output edge the window anhored to

- padding
    - Space between main window content and its border

- spacing
    - Space between [RowItem](#rowitem) stack in window

- animation_duration
    - Used in [ExpanderItem](https://github.com/oisanjaya/medius/wiki#expanderitem) revealer animation

- rounded_corner
    - Default corner of widgets

- close_timeout
    - Timeout to close medius which started after mouse leaves main window surface
    - A value of `-1` means timeout disabled, and medius window have to be closed manually

## RowItem

This is heart of medius, RowItem present widgets it contains stacked horizontally as columns. 

Each RowItem holds a revealer that contains all [ExpanderItem](https://github.com/oisanjaya/medius/wiki#expanderitem) its children have. All RowItem children can control this revealer by a [ButtonWidget](https://github.com/oisanjaya/medius/wiki/Widgets#buttonwidget) with expander property.

RowItem must be named, this name will be appended to a CSS class name of the RowItem underlying widget so user can easily style targeted widget.

Here's some example how to use and name a RowItem:

```
 _vv this is the row property_
rows {
    _vv this is the RowItem name_
    name1 {
        _vv this widgets will stacked horizontally_
        button {
            ...
        }
        _vv this slider will be next of a button_
        slider {
            ...
        }
    }
}
```

### Properties

- button
    - Create a [ButtonWidget](https://github.com/oisanjaya/medius/wiki/Widgets#buttonwidget)

- slider
    - Create a [SliderWidget](https://github.com/oisanjaya/medius/wiki/Widgets#sliderwidget)

- list
    - Create a [ListWidget](https://github.com/oisanjaya/medius/wiki/Widgets#listwidget)

- image
    - Create a [ImageWidget](https://github.com/oisanjaya/medius/wiki/Widgets#imagewidget)

- enabled
    - May contain simple command string or have child of periodic state regeneration command. Explained further on [Static or Dynamic State](https://github.com/oisanjaya/medius/wiki/Widgets#static_or_dynamic_state)
    - It should contain a shell command writing on stdout
        - A value of `"0"` hides this [RowItem](#rowitem)

- height
    - Request height of this row