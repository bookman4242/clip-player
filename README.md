# Clip Player

One swipe player for YouTube clip lists. The clips live in the link, so a new topic is a new link, not a new page.

Short link for a saved list: `https://bookman4242.github.io/clip-player/#l=NAME` opens `lists/NAME.json`, shaped `{"title": "...", "clips": [{"v": "VIDEO_ID", "s": 0, "e": 55, "l": "label", "g": "group"}]}` (`g` optional). Names use lowercase letters, digits, `-` and `_`.

Long link format (same as Clip Playlist, plus an optional title and group), still supported:

    https://bookman4242.github.io/clip-player/#p1=ID~start~end~label[~group]|ID~start~end~label&t=Title

- Clips are joined by `|` (written `%7C`); fields by `~`.
- `label`, `group` and `t` are URL-encoded twice (a space is `%2520`).
- Optional `&r=1.5` sets the starting speed (default 2x).

Only YouTube's own player sits on the video, with its normal controls, ads and Skip button. Clip Player's controls sit in a panel below the video. Swipe up on the **↕ Swipe** strip in that panel for the next clip, down for the previous one, and tap the strip to pause or play (a mouse drag that starts on the strip still counts if it is released off it). The ▲ ▶ ▼ buttons do the same. The ⛶ button fills the screen without forcing landscape; the panel stays below the video there and scrolls if it is tall. The player remembers your place in each list on each device.

Keyboard, while focus is not on the video, a button, a link or a form field: ↓, →, PageDown or N for the next clip; ↑, ←, PageUp or P for the previous one; Space or K to pause; S to star; F for full screen. Escape leaves full screen or the app view from anywhere. Keys pressed with Shift, Ctrl, Alt or Cmd are ignored.

Opened from the home screen or as an installed web app, the player fills the window; **List & speed** returns to the page with the list and the speed menu. **Cast setup** opens written steps for sharing only this window through macOS Screen Mirroring ("Share a Window"); it does not cast by itself.

Starring: tap ☆ in the panel below the video (S on a keyboard, or the star beside a clip in the list) to star the clip. Stars are saved per list on each device. Under the player, **Share starred** opens the phone's share sheet (or copies) with a text list of the starred clips, each with a YouTube link at its start time, plus a link that plays only the starred clips. **Copy starred** copies the same text, and **Play starred only** opens that link.

Official link: a clip in a saved list can carry `"official": {"url": "https://...", "label": "Official trailer"}`. The player shows it as a tappable button in the panel below the video, in full screen too, and the starred-clip text includes it. Clips without it look as before.

On-screen info: a clip can also carry `"term"` (the search term), `"title"` (the YouTube video title) and `"channel"`, plus `"story"` (one sentence on the story behind it). Any of them shows in an info box in the panel below the video, in full screen too; a missing title falls back to the clip's label.

Full video: every clip has a "▶ Full video" button beside the video title in that info box that opens the whole YouTube video from the start. It is built from the clip's video id, so lists need no extra field; clips with no title show their label there.
