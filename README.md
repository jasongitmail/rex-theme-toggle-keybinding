# Rex theme toggle keybinding

Press **Command–Shift–M** in Rex for Mac to switch between light and dark appearance. Press **Command–Shift–T** to open the theme selector.

Add this line to your Rex configuration, usually `~/.config/rex/init.lua`:

```lua
dofile("/path/to/rex-theme-toggle-keybinding/rex_dark_mode_keybinding.lua")
```

Put it after any other Lua bindings for these keys. If a shortcut in Rex Settings takes precedence, clear that shortcut there. Then run `rex config reload` or select **Reload Config** in the Rex command palette.

The binding uses Rex’s built-in [Switch Appearance Mode](https://www.superlogical.com/rex/docs/reference/mac-actions) action.
