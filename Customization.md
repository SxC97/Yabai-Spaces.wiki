## Customization
This plugin has support for unique left and right bookshelfs, dividors between numbers, and coloring for both the text fot the spaces and a different color for the selected space. Also includes a compact mode to save space!

### Colors
The plugin supports all 8 ANSI colors `BLACK` `RED` `GREEN` `YELLOW` `BLUE` `MAGENTA` `CYAN` and `WHITE`.
You can set a unique color for both the selected space and the unselected spaces. That gives you a total of 56 unique color combinations!

Some example color schemes to get you started.

Name | Settings | Preview
-----|----------|--------
Aqua | `COLOR=$BLUE Default=$WHITE` | ![Aqua](https://github.com/SxC97/Yabai-Spaces/blob/master/Images/Colors/Aqua.png)
Christmas | `COLOR=$RED Default=$GREEN` | ![Christmas](https://github.com/SxC97/Yabai-Spaces/blob/master/Images/Colors/Christmas.png)
Cash | `COLOR=$WHITE Default=$GREEN` | ![Cash](https://github.com/SxC97/Yabai-Spaces/blob/master/Images/Colors/Cash.png)
Vaporwave | `COLOR=$MAGENTA Default=$WHITE` | ![Vapor](https://github.com/SxC97/Yabai-Spaces/blob/master/Images/Colors/Vapor.png)
Outrun | `COLOR=$YELLOW Default=$MAGENTA` | ![Outrun](https://github.com/SxC97/Yabai-Spaces/blob/master/Images/Colors/Outrun.png)
Ikea | `COLOR=$YELLOW Default=$BLUE` | ![Ikea](https://github.com/SxC97/Yabai-Spaces/blob/master/Images/Colors/Ikea.png)
Mirror's Edge | `COLOR=$RED Default=$WHITE` | ![Mirror](https://github.com/SxC97/Yabai-Spaces/blob/master/Images/Colors/Mirror.png)
Mono | `COLOR=$WHITE Default=$BLACK` | ![Mono](https://github.com/SxC97/Yabai-Spaces/blob/master/Images/Colors/Mono.png)

### Separators
This plugin also supports most unicode charecters and emojis for the dividors between spaces and the bookendings.

Here are some example configurations to get you started.

Name | Settings | Preview
-----|----------|--------
Simple | `LEFT=' ' DIV=' ｜ ' RIGHT=' ' SELECTLEFT='｜' SELECTRIGHT='｜'` | ![Simple](https://github.com/SxC97/Yabai-Spaces/blob/master/Images/Separators/Simple.png)
Web Developer | `LEFT='{ ' DIV=' \\ ' RIGHT=' }' SELECTLEFT='<' SELECTRIGHT='>'` | ![Web](https://github.com/SxC97/Yabai-Spaces/blob/master/Images/Separators/Web.png)
Jason | `LEFT='[ ' DIV=' : ' RIGHT=' ]' SELECTLEFT='{' SELECTRIGHT='}'` | ![Jason](https://github.com/SxC97/Yabai-Spaces/blob/master/Images/Separators/Jason.png)
Writer | `LEFT='\( ' DIV=' \" ' RIGHT=' \)' SELECTLEFT='\*' SELECTRIGHT='\*'` | ![Writer](https://github.com/SxC97/Yabai-Spaces/blob/master/Images/Separators/Writer.png)
Mathematics | `LEFT='≺ ' DIV=' ∿ ' RIGHT=' ≻' SELECTLEFT='⟦' SELECTRIGHT='⟧'` | ![Math](https://github.com/SxC97/Yabai-Spaces/blob/master/Images/Separators/Math.png)
Menacing | `LEFT='「 ' DIV=' ° ' RIGHT=' 」' SELECTLEFT='「' SELECTRIGHT='」'` | ![Menacing](https://github.com/SxC97/Yabai-Spaces/blob/master/Images/Separators/Menacing.png)
Peacefull | `LEFT='☛ ' DIV=' ✦ ' RIGHT=' ☚' SELECTLEFT='~' SELECTRIGHT='~'` | ![Peace](https://github.com/SxC97/Yabai-Spaces/blob/master/Images/Separators/Peace.png)

### Space Indicators
This plugin supports different dividers to go between spaces. 

Here are some example configurations to get you started.
Name | Settings | Preview
-----|----------|--------
Arabic | `SPACES="1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 0"` | ![Arabic](https://github.com/SxC97/Yabai-Spaces/blob/master/Images/Spaces/Arabic.png)
Numbers | `SPACES="ONE TWO THREE FOUR FIVE SIX SEVEN EIGHT NINE TEN ELEVEN TWELVE THIRTEEN FOURTEEN FIFTEEN SIXTEEN ZERO"` | ![Numbers](https://github.com/SxC97/Yabai-Spaces/blob/master/Images/Spaces/Numbers.png)
Roman | `SPACES="I II III IV V VI VII VIII IX X XI XII XIII XIV XV XVI N"` | ![Roman](https://github.com/SxC97/Yabai-Spaces/blob/master/Images/Spaces/Roman.png)
Circles | `SPACES="① ② ③ ④ ⑤ ⑥ ⑦ ⑧ ⑨ ⑩ ⑪ ⑫ ⑬ ⑭ ⑮ ⑯ ⓪"` | ![Circles](https://github.com/SxC97/Yabai-Spaces/blob/master/Images/Spaces/Circles.png)
Negative | `SPACES="❶ ❷ ❸ ❹ ❺ ❻ ❼ ❽ ❾ ❿ ⓫ ⓬ ⓭ ⓮ ⓯ ⓰ ⓿"` | ![Negative](https://github.com/SxC97/Yabai-Spaces/blob/master/Images/Spaces/Negative.png)
Emoji | `SPACES="😀 🐶 🍎 ⚾️ 📱 💎 📩 ❤️ 🌐 🔔 🇮🇳 🐵 🎬 🎲 🚗 🚀 🚫"` | ![Emoji](https://github.com/SxC97/Yabai-Spaces/blob/master/Images/Spaces/Emoji.png)

### Compact Mode
Compact Mode eliminates all spaces from the string and saves some space if menubar real estate is at a premium.

Normal Mode | Compact Mode
------------|-------------
![Normal](https://github.com/SxC97/Yabai-Spaces/blob/master/Images/Compact/Normal.png) | ![Compact](https://github.com/SxC97/Yabai-Spaces/blob/master/Images/Compact/Compact.png)

### Fonts
Font variable allows you to change the font and size. Also supports font ligatures! The screenshots show the font [FuraCode Retina Nerd Font Mono](https://github.com/ryanoasis/nerd-fonts/tree/master/patched-fonts/FiraCode/Retina).

Note: A monowidth font is recomended. [List of monowidth programming fonts](https://app.programmingfonts.org)
Note: If you use a [Nerd Font Patched](https://www.nerdfonts.com) font, you will have access to several _more_ unique icons!

### Language support
Included UTF Encoding variable _should_ allow support for multiple languages. Testers are welcome!