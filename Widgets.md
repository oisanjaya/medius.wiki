## ButtonWidget

### Behaviours

- General
    - Use `button` keyword as node name
    - Buttons may only be a child of a [RowItem](https://github.com/oisanjaya/medius/wiki#rowitem) or a [ExpanderItem](https://github.com/oisanjaya/medius/wiki#expanderitem)
    - Common widget's `label` are placed below icon if not `hidden`

- Button type
    - The button is a toggle if both `on_click_on` and `on_click_off` supplied, otherwise the button is a normal button
    - If `expander` property set, it will create a trigger button labelled ">" and positioned next to main button
        - Default styling of theese button try to emulate as if theese two button are single button (i.e. no gaps and no rounded corners between them)

- Icons
    - If final icon name applied to button is `"none"` the icon is hidden
    - On button creation `icon_off` property takes precedence over `icon_on` unless icon_off is `"none"`
    - On state regeneration, if state result is `0` then `icon_off` is used, otherwise `icon_on` is used
    - Icon size is determined at button creation

### Properties

- on_click_on
    - A shell command to run when button is clicked; if button is a toggle button this command only run when button state is Active
    - May have `regenerate_list` argument that regenerates [ListWidget](#listwidget) contained in this button's parent [RowItem](https://github.com/oisanjaya/medius/wiki#rowitem)

- on_click_off
    - A shell command to run when toggle button is clicked and button state is Inactive. Note: if `on_click_on` absent, this command will never run

- expander
    explained in [ExpanderItem](https://github.com/oisanjaya/medius/wiki#expanderitem)

- get_state
    - It should contain a shell command writing on stdout a single integer number.
        - A Value of `0` makes button state Inactive if button is a toggle button and set `icon_off` as button icon
        - A Value other than `0` makes button state Active, if button is a toggle button and set `icon_on` as button icon
        - On no `get_state` supplied, default toggle button state is Inactive
    - May contain simple command string or have child of periodic state regeneration command. Explained further on [Static or Dynamic State](#static_or_dynamic_state)
    - If it contains simple command, icon and button state regeneration only run once on creation
    - If this property not supplied or has empty string `""` as value, icon and button state regeneration never called

- icon-on
    - A named icon according to [XDG Icon Theme Specification](http://www.freedesktop.org/wiki/Specifications/icon-theme-spec)
    - This icon will be used when button state is Active
    - Has default value of `"none"`

- icon-off
    - A named icon according to [XDG Icon Theme Specification](http://www.freedesktop.org/wiki/Specifications/icon-theme-spec)
    - This icon will be used when button state is Inactive
    - Has default value of `"none"`

- icon-size
    - The size in pixels to display icons at


## ImageWidget

### Behaviours

- General
    - Use `image` keyword as node name
    - Images may only be a child of a [RowItem](https://github.com/oisanjaya/medius/wiki#rowitem) or a [ExpanderItem](https://github.com/oisanjaya/medius/wiki#expanderitem)
    - The image will behave like CSS' `object-fit: contain` in its container
    - Common widget's `label` are placed below image if not `hidden`

### Properties

- get_state
    - It should contain a shell command writing on stdout an URI to an image file.
        - It work both using local and remote files
        - For local file, absolute path must be used
        - On invalid URI given, no image are being displayed
    - May contain simple command string or have child of periodic image regeneration command. Explained further on [Static or Dynamic State](#static_or_dynamic_state)
    - If it contains simple command, image only fetched once on creation


## SliderWidget

### Behaviours

- General
    - Use `slider` keyword as node name
    - Sliders may only be a child of a [RowItem](https://github.com/oisanjaya/medius/wiki#rowitem) or a [ExpanderItem](https://github.com/oisanjaya/medius/wiki#expanderitem)
    - Common widget's `label` are placed below slider if not `hidden`
    - Slider value granularity is 1 in range of `range_low`..`range_high`, that is slider always generate an integer value
    - `on_change` will be called after slider's value stable at one point some short time

- Button type
    - Slider's [ButtonWidget](#buttonwidget) only shown if either `on_click_on` or `on_click_off` supplied
    - Slider's [ButtonWidget](#buttonwidget) is a toggle if both `on_click_on` and `on_click_off` supplied, otherwise the button is a normal button

- Icons
    - If final icon name applied to button is `"none"` the icon is hidden
    - When slider's [ButtonWidget](#buttonwidget) shown, icon is owned by slider's [ButtonWidget](#buttonwidget)
    - When slider's [ButtonWidget](#buttonwidget) hidden, icon still shown before slider as static image

- Popover Button
    - Popover button only shown if `popover_menu` supplied. More explanation in [PopoverWidget]

### Properties

- icon_on
    - Property to be passed onto slider's [ButtonWidget](#buttonwidget)

- icon_off
    - Property to be passed onto slider's [ButtonWidget](#buttonwidget)

- on_click_on
    - Property to be passed onto slider's [ButtonWidget](#buttonwidget)

- on_click_off
    - Property to be passed onto slider's [ButtonWidget](#buttonwidget)

- icon-size
    - Property to be passed onto slider's [ButtonWidget](#buttonwidget)

- get_state
    - May contain simple command string or have child of periodic state regeneration command. Explained further on [Static or Dynamic State](#static_or_dynamic_state)
    - It should contain a shell command writing on stdout
        - Command must generate 2 fields separated by tab character
        - First field is a value to be used as slider's value
            - It must be an integer in range of `range_low`..`range_high`
        - Second field determine whether corresponding slider's [Button Widget](#buttonwidget) is in Active state
            - A value of `"0"` set slider's [ButtonWidget](#buttonwidget) state Inactive, otherwise set as slider's [ButtonWidget](#buttonwidget) state Active
    - If it contains simple command, icon and button state only run once on creation

- on_change
    - A shell command to run when slider changed value.
    - This is a [Parameterized Command](#parameterized_command); it will be supplied with slider's value
        - Slider's value are an integer in range of `range_low`..`range_high`

- range_low
    - Lowest value used as slider's value
    - Has default value of `0`

- range_high
    - Highest value used as slider's value
    - Has default value of `100`

- popover_menu
    - A KDL node to be supplied to a [PopoverWidget]


## ListWidget

### Behaviours

- General
    - Use `list` keyword as node name
    - Sliders may only be a child of a [RowItem](https://github.com/oisanjaya/medius/wiki#rowitem) or a [ExpanderItem](https://github.com/oisanjaya/medius/wiki#expanderitem)
    - Common widget's `label` are placed below slider if not `hidden`
    - Each line always has a button indicating corresponding item state
    - On each state regeneration the list children are cleared then recreate using new state

- List Button
    - The button is labelled `✓` indicating that list item is Active
    - The button is labelled `-` indicating that list item is Inactive
    - On button click when list item is Active `on_click_on` are run and when Inactive `on_click_off` are run
    - Both `on_click_on` and `on_click_off` are [Parameterized Command](#parameterized_command); it will be supplied with list item's value
        - List item got its value from first field of `generate` command

### Properties

- generate
    - It should contain a shell command writing on stdout
    - Should generate a list separated by newline character. Each line become an entry to the list.
    - Each line must generate 3 fields separated by tab character
        - First field is a value to be pass into command
        - Second field is a label to be shown as list entry
        - Third field determine whether corresponding list entry in Active state
            - Third field should only output a "0" or a "1"

- on_click_on
    - A command that runs when list entry in Active state
    - This is a [Parameterized Command](#parameterized_command); it will be supplied with coresponding list value
        - The list got its value from second field of `generate` command result

- on_click_off
    - A command that runs when list entry in Inactive state
    - This is a [Parameterized Command](#parameterized_command); it will be supplied with coresponding list value
        - The list got its value from second field of `generate` command result

- hover_color
    - Color used to highlight list entry on mouse hover

- max_height
    - Maximum height of List Widget, if total list children height exceeds this number, scrolled window will be shown
    - Has default value of `600`


## PopoverWidget

### Behaviours

- General
    - Use `popover_menu` keyword as node name
    - Popover may only be a child of a [SliderWidget](https://github.com/oisanjaya/medius/wiki#sliderwidget)
    - Common widget's `label` are ignored
    - It will create a trigger button labelled ">" and positioned next to [SliderWidget](https://github.com/oisanjaya/medius/wiki#sliderwidget)
    - Popover menu will be shown near trigger button
    - Menu item generation happens on clicking trigger button

### Properties

- generate
    - It should contain a shell command writing on stdout
    - Should generate a list separated by newline character. Each line become an entry to the list.
    - Each line must generate 2 fields separated by tab character
        - First field is a value to be pass into command
        - Second field is a label to be shown as menu entry
- on_click_on
    - A command that runs when list entry in Active state
    - This is a [Parameterized Command](#parameterized_command); it will be supplied with clicked menu item
        - The value is first field of `generate` command result


## ExpanderItem

### Behaviours

- General
    - Use `expander` keyword as node name
    - Expander item may only be a child of a [ButtonWidget](#buttonwidget)
    - It contain list of widgets that are stacked vertically in a container
        - The container is a revealer owned by button's parent

- Triggering
    - On clicking expander button, [ButtonWidget](#buttonwidget) will inform its parent to reveal this Expander item
    - In case of currently there is another expander item revealed on [ButtonWidget](#buttonwidget)'s parent, clicking expander button will hide currently revealed expander



## Static or Dynamic State

While some system state are seldom changes and we only need to get theese state just once on invoking medius, some other system state are dynamic and rapidly changes over time. To handle theese cases a simple shell command may be suffice for some "get_state" actions, but for dynamically changing state this "get_state" action have to be called regularly to update current state.

On properties that supports [Static or Dynamic State](#static_or_dynamic_state) there are two possible value of theese properties:
- If simple shell command supplied this commanad will be run once, usually at creation of widget owning this property
- If a node supplied as value then this "get_state" action considered dynamic
    - `command` property in this child node are called every `interval` seconds
    - `interval` property set timeout between two consecutive `command` calls


## Parameterized Command

Some commands need an argument to run, so in properties that supports [Parameterized Command](#parameterized_command) medius apply a special treatment before run theese commands:
- First character of theese properties value considered an argument token. It is not part of command to be run, it will be removed before running the command
- All occurences (except first character) will be in-place replaced by a value supplied by coresponding widget
- If you don't need arguments for you command, you still have to specify an argument token. Choose any character that doesn't appear in you intended command