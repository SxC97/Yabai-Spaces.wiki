## Installation and Configuration Instructions

1. Download the yabai.1d.sh file and drop into the Bitbar plugin folder.
    * By default the plugin runs once a day, if you don't want to implement the Yabai integration below, you can rename it to yabai.1s.sh to have it run once a day. This is still slower than the Yabai integration outlined below and increases cpu usage quite a bit. This configuration is supported but is not recomended.
1. (optional)Set UTF encoding for your language. By default this plugin should support english and spanish. Please open an issue if you have problems with other languages.
1. Ensure that the location of your .yabairc, .shkdrc, and yabai plugin file are accurately reflected in the if statements at the top of the document.
1. Set $COMPACT to `TRUE` or `FALSE`
1. Set $COLOR and $DEFAULT
1. Set bookend icons, divider icons, and selected icons.
1. Set font and size
1. Set Spaces to Arabic numerals, written numbers, roman numbers, emojis, circled, inverted, or unicode icons.