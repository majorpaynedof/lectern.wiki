# Getting Started

## Connect to your server

When Lectern first opens, it asks for three things:

| Field | What to enter |
|---|---|
| **Server** | The address you use for Audiobookshelf in a browser, for example `http://192.168.1.50:13378` or `https://abs.example.com`. |
| **Username** | Your Audiobookshelf username. |
| **Password** | Your Audiobookshelf password. |

Click **Sign in**. Lectern remembers you, so you won't need to do this again.

### Signing in with an API key

You can click **Use an API key instead** and paste a key. To create one, open Audiobookshelf in your browser and go to **Settings → API Keys**. This works well if you sign in through single sign-on (OpenID) or don't want Lectern to store a password-based session.

## Where your sign-in is kept

Your server address and sign-in are saved encrypted for your Windows user, in `%APPDATA%\Lectern\Lectern`. Lectern never sends them anywhere except your own server.

## Libraries

If your server has more than one audiobook library, they're listed in the sidebar under **Libraries**. Click one to switch. Podcast libraries aren't shown.

## Signing out

Click the sign-out arrow next to your name at the bottom of the sidebar.
