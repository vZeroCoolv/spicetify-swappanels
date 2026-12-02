# SwapPanels

A Spicetify theme that rearranges Spotify's layout:

**Your Library | Now Playing | Home**

- The Now Playing / DJ view moves to the big center area.
- The video or cover art fills the full width as a band across the top (half the window height).
- Lyrics sit right underneath, full width.
- Home becomes a fixed-width panel on the right.
- Keeps Spotify's normal colors.

![Preview](preview.png)

## Install

**Marketplace:** search for "SwapPanels" in the Spicetify Marketplace Themes tab and click Install.

**Manual (PowerShell):**

```powershell
$theme = "$env:APPDATA\spicetify\Themes\SwapPanels"
New-Item -ItemType Directory -Force -Path $theme | Out-Null
# copy user.css and color.ini from this repo into $theme, then:
spicetify config current_theme SwapPanels color_scheme Spotify
spicetify apply
```

## Customize

Edit the top of `user.css`:

- `--home-width` sets how wide the Home panel is (default `550px`).
- `--np-art-height` sets how tall the video/cover band is (default `50vh` = half the window).

To see the whole picture instead of a cropped band, change `object-fit: cover` to `object-fit: contain`.

## Notes

- Open the Now Playing view (the button in the bottom-right of the player bar) for the center panel to show.
- Spotify updates can change class names. If the layout breaks after an update, please open an issue.
- Tested with Spicetify v2.46.7 on Windows.
