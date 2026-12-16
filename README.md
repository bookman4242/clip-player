# Clip Player

One swipe player for YouTube clip lists. The clips live in the link, so a new topic is a new link, not a new page.

Short link for a saved list: `https://bookman4242.github.io/clip-player/#l=NAME` opens `lists/NAME.json`, shaped `{"title": "...", "clips": [{"v": "VIDEO_ID", "s": 0, "e": 55, "l": "label", "g": "group"}]}` (`g` optional). Names use lowercase letters, digits, `-` and `_`.

Long link format (same as Clip Playlist, plus an optional title and group), still supported:

    https://bookman4242.github.io/clip-player/#p1=ID~start~end~label[~group]|ID~start~end~label&t=Title

- Clips are joined by `|` (written `%7C`); fields by `~`.
- `label`, `group` and `t` are URL-encoded twice (a space is `%2520`).
- Optional `&r=1.5` sets the starting speed (default 2x).

Swipe up for the next clip, down for the previous one, tap to pause. The ⛶ button fills the screen without forcing landscape. The player remembers your place in each list on each device.
