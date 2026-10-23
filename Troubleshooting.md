# Troubleshooting

## Windows won't let me open the installer or Lectern

Releases aren't code-signed yet.

- **SmartScreen** ("Windows protected your PC"): click **More info → Run anyway**.
- **Smart App Control** ("An Application Control policy has blocked this file"): Windows blocks unsigned apps entirely while this is on. Signing is planned. Until then, Lectern can't run while Smart App Control is turned on.

## Lectern says it's offline, but my server is up

- Check that the server address works in a browser **on the same PC**.
- If your server just restarted or updated, click **Try again** on the offline banner, or wait. Lectern retries every 2 minutes.
- A VPN, firewall or reverse proxy can block Lectern even when the browser works. Try the server's local address.

## I keep getting signed out

Newer Audiobookshelf servers (2.26 and later) use short-lived sign-ins that Lectern renews automatically. If you're still signed out regularly:

- Make sure you're on the latest Lectern. Older versions could lose a renewed sign-in.
- Or sign in with an **API key** instead (Audiobookshelf **Settings → API Keys**), which doesn't need renewing.

## A book won't play

- Look at the **Playback problem** message at the bottom of the window.
- If the book is xHE-AAC, see [Audio Formats and xHE-AAC](Audio-Formats-and-xHE-AAC).
- Try playing the same book in the Audiobookshelf web app. If it fails there too, the file itself may be damaged.

When reporting a problem, please include the playback message and your Lectern version (**Appearance → About**).

## Media keys or the Quick Settings tile don't work

- Only one app controls the media keys at a time. Pause or close other media apps, such as a browser tab playing audio or Spotify.
- The tile appears once a book is playing.

## Resetting Lectern

To start fresh, close Lectern and delete `%APPDATA%\Lectern`. This removes your sign-in, settings and downloads.

## Still stuck?

[Open an issue](https://github.com/majorpaynedof/lectern/issues) with your Lectern version, your Windows version, and what happened.
