# Will rofi ever support Wayland?

**TL;DR**: Maybe.

“Wayland support” is a quite vague notion, and it is not only to rofi to make all the work.

## Xwayland

Wayland compositors can already support rofi by supporting Xwayland.
Xwayland is a special X11 server, that will forward windows to the Wayland compositor.  
By supporting it, a Wayland compositor will be able to display X11 clients the same way the usual X11 server would do.

For compositors based on [wlc](https://github.com/Cloudef/wlc), wlc itself takes care of this support, but it has bugs (as of 2016-08-14).  
For compositors based on [libweston](https://cgit.freedesktop.org/wayland/weston/), this support is split in three parts.
* The Xwayland server launch: has to be implemented in the compositor itself (for safe signal handling).
* The X window manager code: it is a runtime loadable module shipped with libweston that compositors have to load.
* The window management code: this is the core code of a compositor.
These three parts need some glue to work together. A compositor using the helper libweston-desktop library will use the same API for Wayland and Xwayland clients.

But rofi is no regular X11 client. rofi uses the "override-redirect" X11 window property, to escape from the X window manager (and, e.g. not being tiled). This can lead to some more issues, especially on the input grabs.

## Native Wayland support

And why not native Wayland support?

In a Wayland environment, clients have no control over their surface position, and they cannot grab the input. This is a feature, and most clients will deal with it perfectly, because they have no need for such things.

But rofi need that, so it cannot work out-of-the-box with Wayland. It needs a way to tell the compositor about that, and the compositor needs to understand.  
As a side requirement, the protocol used to that end should **not** make rofi order the compositor about anything; Wayland prefers *descriptive* protocols.

This (hypothetical) protocol would need an implementation in rofi, and in every compositors wanting to support it. This may happen, probably not soon.  
Also, big Desktop Environment (GNOME, KDE, E), will unlikely ever support it.