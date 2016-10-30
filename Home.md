Welcome to the rofi wiki!

[ README First when creating an issue] (../blob/master/.github/CONTRIBUTING.md)

# Documentation

* [Getting Started](getting-started)
* [Manpage](rofi-manpage)
* [Debugging](Debugging Rofi)
* [F.A.Q.](Frequently-Asked-Questions)

# Developer Information


# Others
* [dmenu Specs](dmenu_specs)

# F.A.Q.
* [Position rofi on screen](WindowPosition)
* [Custom Keymaps](Custom-Keymaps)
* [Show aliases in run menu](../issues/97)
* [xkbcommon: ERROR: couldn't find a Compose file for locale `<your locale>`](xkbcommon-FAQ#compose)
* [Using Rofi with Fish Shell](Using-Rofi-with-Fish-Shell)
* [Using rofi with compton](Using-rofi-with-compton)
* [Wayland support?](Wayland)
* Use **rofi** to get arbitrary user input

  ```bash
bla=$(rofi -dmenu -input /dev/null -prompt "Enter Text > ")
```
* **rofi** gives the following message: `Mode keys not enabled. Please add it to the list of enabled modi: combi,drun`

   **rofi** allows you to, at run time, switch between multiple modi (default keybinding Ctrl-Tab). With `-show` you indicate the mode you want to select when opening. If the mode is not in the list, **rofi** will complain, but still show it. To solve this warning, add your view to the `-modi` list.
