## Installation and Configuration Instructions

1. Download the yabai.1d.sh file and drop into the Bitbar plugin folder.
    * By default the plugin runs once a day, if you don't want to implement the Yabai integration below, you can rename it to yabai.1s.sh to have it run once a day. This is still slower than the Yabai integration outlined below and increases cpu usage quite a bit. This configuration is supported but is not recomended.
1. (optional)Set UTF encoding for your language. By default this plugin should support english and spanish. Please open an issue if you have problems with other languages.
1. Ensure that the location of your .yabairc, .shkdrc, and yabai plugin file are accurately reflected in the if statements at the top of the document.
1. Set COMPACT to `TRUE` or `FALSE`
1. Set COLOR and DEFAULT
1. Set bookend icons, dividor icons, and selected icons.
1. Set font and size
1. Set Spaces to arabic numerals, written numbers, roman numbers, emojis, or unicode icons.## Yabai and SHKD Integration

1. open the .yabairc file and add the following at the bottom. See example .yabairc file linked above if you are confused.

```
yabai -m signal --add event=space_changed action="open 'bitbar://refreshPlugin?name=yabai.1d.sh'"
yabai -m signal --add event=display_added action="open 'bitbar://refreshPlugin?name=yabai.1d.sh'"
yabai -m signal --add event=display_removed action="open 'bitbar://refreshPlugin?name=yabai.1d.sh'"
yabai -m signal --add event=display_changed action="open 'bitbar://refreshPlugin?name=yabai.1d.sh'"
yabai -m signal --add event=display_moved action="open 'bitbar://refreshPlugin?name=yabai.1d.sh'"
```
This adds rules that refresh the yabai plugin whenever the space is changed, display is added, removed, changed, or moved.

1. open the .skhdrc file and append the following to the `create desktop, move window and follow focus`, `create desktop and follow focus`, `destroy desktop`, `fast focus desktop`, `send window to desktop and follow focus`, `send window to monitor and follow focus`, `Move space left`, `Move space right`, and `focus monitor` hotkeys. 
See example .skhdrc file linked above if you are confused.

` && open 'bitbar://refreshPlugin?name=yabai.1d.sh'`

This refreshes the plugin whenever you enter the shortcut for creating, destroying, moving, or focusing spaces. If you changed the file name to update more often, that needs to be reflected here.