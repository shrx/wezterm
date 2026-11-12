---
tags:
  - appearance
  - tab_bar
---
# `prefer_icon_title = true`

{{since('nightly')}}

Applications can set two titles: the window title with `OSC 2` and the
icon title with `OSC 1`.  When set to `true`, the pane title is the icon
title if one has been set, otherwise the window title.  Shell frameworks
such as oh-my-zsh use the icon title for a short title, often just the
current directory.

When set to `false`, the pane title is always the window title, so the
tab bar and window title show the same text as terminals that ignore
the icon title.

```lua
config.prefer_icon_title = false
```
