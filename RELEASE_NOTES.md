# DIALHOT release notes

> HotKeys: one key types a whole command on The Major BBS v10
>
> By Marc (Dialsoft) and Claude (Anthropic AI). HotKeys 1.0 to 2.6 were written by Richard Iglar.

Newest first. Each `## vX.Y.Z` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIALHOT\DIALHOT.RLN.

## v3.0.2 (2026-12-26) Forms open

> Personal keys, control keys and settings no longer lock up the caller who opens them

Fixed
- **P** (personal HotKeys), **K** (control keys) and **S** (settings) locked up
  the channel: the form never came and no key was taken any more. The BBS locks
  the keyboard until a form has been sent, and HotKeys forgot to send it. 3.0.1
  has this fault.

Nothing else has changed. Your settings and data stay as they are.

## v3.0.1 (2026-12-25) HotKeys for The Major BBS v10

> The 1997 HotKeys, written again for v10

**New**

- Runs on The Major BBS v10. No activation code, no trial period.
- A HotKeys page in the menu, with full screen forms for personal keys,
  control keys and settings. Changes work at once, without a restart.
- Esc cancels the line, next to Ctrl-A. Cursor and function keys no longer
  leave stray characters on the line.
- `/HOTLIST`, and names of your own for all four commands.
- Personal HotKeys can hold several lines (`~` is ENTER). A wait time, a limit
  on lines and a list of blocked commands keep callers from flooding others.
- Keys (security) for HotKeys as a whole, personal keys, colors and hidden keys.
- Text variables with the command names, for your menus.
- Installer, uninstaller, install guide and manual.

**Fixed since 2.6**

- Control keys whose description starts with `@` were shown to everyone. Now
  only users with the right key see them.
- `/HOTKEYS` read one entry past the end of the list of control keys.
- Many color changes on one line could write past the end of a buffer.
- Accented letters were handled as the wrong characters.
- A caller could flood others by holding down a personal HotKey with `~` in it.
- Ctrl-J turned HotKeys off. It is ENTER now, as in the rest of the BBS.

**Works together with other modules**

- Games, full screen editors and two-factor logon read the keyboard themselves.
  HotKeys stay out of their way and come back within a second afterwards.
- Nothing is remembered of what is typed while the BBS hides it.

**Good to know**

- Control keys and personal keys of HotKeys 2.6 are not taken over. Set them
  again on the HotKeys page.
