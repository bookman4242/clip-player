# Clip Player

One swipe player for YouTube clip lists. The clips live in the link, so a new topic is a new link, not a new page.

Short link for a saved list: `https://bookman4242.github.io/clip-player/#l=NAME` opens `lists/NAME.json`, shaped `{"title": "...", "clips": [{"v": "VIDEO_ID", "s": 0, "e": 55, "l": "label", "g": "group"}]}` (`g` optional). Names use lowercase letters, digits, `-` and `_`.

Long link format (same as Clip Playlist, plus an optional title and group), still supported:

    https://bookman4242.github.io/clip-player/#p1=ID~start~end~label[~group]|ID~start~end~label&t=Title

- Clips are joined by `|` (written `%7C`); fields by `~`.
- `label`, `group` and `t` are URL-encoded twice (a space is `%2520`).
- Optional `&r=1.5` sets the starting speed (default 2x).

Swipe up for the next clip, down for the previous one, tap to pause. The ⛶ button fills the screen without forcing landscape. The player remembers your place in each list on each device.

Starring: tap ☆ on the video (S on a keyboard, or the star beside a clip in the list) to star the clip. Stars are saved per list on each device. Under the player, **Share starred** opens the phone's share sheet (or copies) with a text list of the starred clips, each with a YouTube link at its start time, plus a link that plays only the starred clips. **Copy starred** copies the same text, and **Play starred only** opens that link.

Official link: a clip in a saved list can carry `"official": {"url": "https://...", "label": "Official trailer"}`. The player shows it as a tappable button at the bottom left of the video that stays visible, in full screen too, and the starred-clip text includes it. Clips without it look as before.

On-screen info: a clip can also carry `"term"` (the search term), `"title"` (the YouTube video title) and `"channel"`, plus `"story"` (one sentence on the story behind it). Any of them shows in a box at the top left of the video, in full screen too; a missing title falls back to the clip's label. Clips with none of the three look as before.

Full video: every clip has a "▶ Full video" button beside the video title in the top-left info box that opens the whole YouTube video from the start. It is built from the clip's video id, so lists need no extra field; clips with no title show their label there.
