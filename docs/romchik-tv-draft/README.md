# Romchik TV draft

This is the first configuration draft for the Xiaomi Mi TV build. It uses only keys already
understood by the upstream CleanYourTV launcher (see `themes/README.md`).

## Included

- Five-column app grid and a separate glass dock.
- YouTube pinned explicitly. Other installed apps, including Okko and Kinopoisk, remain
  discoverable in the app grid and App library; their package IDs are deliberately not guessed.
- The cinematic shelf can show when its focused app was last opened from Home; this is not a full recent-apps list.
- Network, Inputs and VPN status controls where the TV firmware exposes them.
- App library and module-card discovery enabled.
- No wallpaper, no heavy ambient animation, reduced motion for a lower-powered TV.

## Not implemented by a theme

A theme cannot add a DeepSeek client, VPN tunnel, AirPlay/Miracast receiver, or a Chromecast
receiver. Those need separate Android apps/services and device testing. This configuration
does not claim those features are working.

## Preview

This folder intentionally contains no screenshot yet. A real 16:9 screenshot must be captured
from the TV after the first installation and remote-control test before proposing this as a
normal upstream theme.
