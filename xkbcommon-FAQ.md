This page will list frequent questions and errors related to xkbcommon


# Compose

## xkbcommon: ERROR: couldn't find a Compose file for locale `<your locale>`

If you see that in rofi’s output, it is quite likely that your locale is wrong, or at least not perfect.

To find a Compose file, xkbcommon looks at the `/usr/share/X11/locale/compose.dir` file, which contains a fixed list of locales, and at `/usr/share/X11/locale/<your locale>/Compose` directly; it expects a perfectly-spelled locale to work.

Wrong example: `en_US.utf8`  
Good example: `en_US.UTF-8`

Related issues: [#400](../issues/400)

# Keymaps

## Supported keymap files features

Some keymaps are using features that used to exist in X11 XKB, but were removed in xkbcommon. You can find a complete list [here](https://xkbcommon.org/doc/current/md_doc_compat.html).

These features are often not necessary and mostly used in customized or variants keymaps.

Related issues: [#354](../issues/354)