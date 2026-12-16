<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/logo/logo-animated.svg">
    <img src="docs/logo/logo-animated-light.svg" alt="YoutubeWatchr" height="72">
  </picture>
</h1>

Show the song you're playing on **YouTube Music** in your OBS stream: cover, title, artist, progress and an equalizer that moves with the music.

<p align="center">
  <img src="docs/themes.gif" alt="The overlay cycling through all fourteen themes: Classic, Liquid glass, Vinyl, Retro hi-fi, True Damage, League of Legends, Counter-Strike, FACEIT, iRacing, Formula 1, Pink Ribbon, macOS, World of Warcraft and Rocket League, each with a live equalizer" width="720">
</p>

- 14 designs, from a clean card to a spinning record, plus game styles for League of Legends, Counter-Strike, FACEIT, World of Warcraft and Rocket League, racing styles for iRacing and Formula 1, a pink ribbon for breast cancer awareness and a macOS window
- An editor in your browser to change colors, fonts, size and more, with a live preview and several overlay profiles
- Host it on your own server with a login: one OBS URL that never changes, and your changes show up in OBS right away
- Or run it only on your own computer, without an account: with just the browser extension through OBS WebSocket, or with a small local server

> **Coming later:** support for Spotify, Deezer and Apple Music is planned. For now YoutubeWatchr works with YouTube Music.

## Setup

There are two ways to run YoutubeWatchr:

- **Online on your server (recommended):** the YoutubeWatchr server runs on your own server, NAS or VPS behind a domain, for example `https://ytw.example.com`. You sign in to the editor, the browser extension sends your music there with a personal key, and OBS loads a fixed URL. Settings are saved on the server, so they follow you to every PC and every change shows up in OBS without touching the source again.
- **Locally on your computer:** nothing to host. The extension talks straight to OBS through OBS WebSocket, or a small server runs on your PC. No login, nothing leaves your computer.

### Online on your server (recommended)

You need a server with **[Docker](https://docs.docker.com/engine/install/)** (or **[Node.js](https://nodejs.org)** 18 or newer), a domain that points to it, and a reverse proxy for HTTPS such as **[Nginx Proxy Manager](https://nginxproxymanager.com)**.

1. **Install it on the server.**

   ```bash
   git clone https://github.com/Fersehet/YoutubeWatchr.git
   cd YoutubeWatchr
   cp .env.example .env
   ```

   Put a password into `.env`:

   ```env
   ADMIN_USER=admin
   ADMIN_PASSWORD=a-long-password
   ```

   Leave `ADMIN_PASSWORD` empty to skip the sign-in (only if nobody else can reach the server, e.g. behind an access list). With `npm start` add `ONLINE=1` to `.env` for that.

   Then start it with `docker compose up -d` (or `npm start`). It listens on port `8974`.

2. **Put it behind your domain.** In Nginx Proxy Manager, add a **Proxy Host**:
   - **Domain Names:** your domain, e.g. `ytw.example.com`
   - **Forward Hostname / IP:** the server's IP (or `youtubewatchr` if Nginx Proxy Manager runs in the same Docker network), **Forward Port:** `8974`
   - Turn on **Websockets Support**. The extension needs it.
   - On the **SSL** tab, request a Let's Encrypt certificate and turn on **Force SSL**.

3. **Sign in.** Open `https://ytw.example.com/editor` and sign in with the user and password from `.env` (without a password the editor opens right away).

4. **Load the extension** on the PC where you listen to music.
   - **Chrome, Edge, Brave, Opera:** download YoutubeWatchr there too (**Code → Download ZIP** on this page), open `chrome://extensions`, turn on **Developer mode**, click **Load unpacked** and pick the `extension` folder.
   - **Firefox:** open `about:debugging#/runtime/this-firefox`, click **Load Temporary Add-on** and pick `extension/manifest.json`. Firefox removes it again when it closes.

5. **Connect the extension.** Click the YoutubeWatchr icon in the browser toolbar, choose **Server** and copy the **Server address** and the **Extension key** from the editor (under **Connection**) into it.
6. **Add it to OBS.** In the editor, click **Copy URL** (it looks like `https://ytw.example.com/overlay/AbC123…`). In OBS click **+** under Sources, choose **Browser**, paste the URL, set the width and height the editor shows (`620` × `200` for most themes) and delete the text in **Custom CSS**.
7. **Play music.** Open [music.youtube.com](https://music.youtube.com) (reload it if it was already open), start a song and **click once anywhere on the page**. The extension shows **Connected to the server** and the editor shows **Music is coming in**.

The click is needed because browsers only allow reading the audio after you interact with the page. Until then the equalizer plays a made-up animation.

Prefer a userscript over the extension? Install the userscript (see below) and set `SERVER` to your address and `KEY` to your extension key at the top of the script.

**Your own start page:** put a folder `website/` next to `server.js` (or set `SITE_DIR` in `.env`) and the server shows its `index.html` on `https://ytw.example.com/`. The editor stays at `/editor`. Without it, `/` leads to the editor.

### Locally on your computer

Download YoutubeWatchr: click **Code → Download ZIP** on this page and unzip it, or run:

```bash
git clone https://github.com/Fersehet/YoutubeWatchr.git
```

#### Option A: extension through OBS WebSocket

Nothing to install besides the extension. You need **OBS 28 or newer**, which has WebSocket built in.

1. **Turn on OBS WebSocket.** In OBS, open **Tools → WebSocket Server Settings**, tick **Enable WebSocket server** and click **Show Connect Info** to see the port (usually `4455`) and the password.
2. **Load the extension** as in step 4 above.
3. **Enter the password.** Click the YoutubeWatchr icon in the browser toolbar, choose **OBS WebSocket** and type the OBS WebSocket password (and the port, if it isn't 4455).
4. **Make the overlay URL.** Double-click `editor.html` in the download. Under **Connection**, choose **OBS WebSocket** and enter the same port and password. Pick a design and click **Copy URL**.
5. **Add it to OBS.** Click **+** under Sources and choose **Browser**. Untick **Local file**, paste the URL, set the width and height the editor shows and delete the text in **Custom CSS**.
6. **Play music** as in step 7 above. The extension icon shows **Connected to OBS**.

#### Option B: local server

You need **[Node.js](https://nodejs.org)** (version 18 or newer).

1. **Start the server.** On Windows, double-click `start-windows.bat`. On macOS or Linux, run `./start.sh` in a terminal. A window opens and says the overlay is running. Keep it open while you stream. Without a `.env` it only runs on your computer and has no login.
2. **Send your music to it**, with one of these:
   - **The extension:** load it as in step 4 above, choose **Server**, enter `http://127.0.0.1:8974` and leave the key empty.
   - **A userscript:** install **[Tampermonkey](https://www.tampermonkey.net)** or **[Violentmonkey](https://violentmonkey.github.io)**, then open this link and click **Install**: **[Install yt-music-now-playing.user.js](https://raw.githubusercontent.com/Fersehet/YoutubeWatchr/main/yt-music-now-playing.user.js)**

     > Chrome only: open the Tampermonkey extension details (`chrome://extensions`) and turn on **Allow User Scripts**, otherwise the script won't run.

3. **Add it to OBS.** Click **+** under Sources and choose **Browser**. URL: `http://127.0.0.1:8974/`, width `620` (`660` for `rocket`), height `200` (`240` for `wow`). Delete the text in **Custom CSS**.
4. **Play music** as in step 7 above.

## Customize it

Open the editor: on your online server at `https://ytw.example.com/editor`, with the local server at **[http://127.0.0.1:8974/editor](http://127.0.0.1:8974/editor)**, or double-click `editor.html` in the download.

![The editor: tabs for the overlay profiles and a preview of the overlay in a sample stream scene on the left, the connection and the settings for theme, layout and colors on the right](docs/editor.png)

1. Pick a theme and change whatever you like. The preview updates right away. Untick **Demo songs** to see your own music.
2. **Online:** that's it. The OBS URL stays the same and OBS shows your changes by itself.
3. **Locally:** click **Copy URL**, paste it into your Browser source in OBS and set the width and height the editor shows under the URL.

The editor remembers your settings. Online it keeps them on the server, so they are the same on every PC.

### Profiles

Want a different look per scene, for example a big card while gaming and a compact one while chatting? The tabs above the preview are your overlay profiles. **+ Profile** makes a copy of the current one, and **⋯** on the open tab renames, duplicates or deletes it. Each profile has its own OBS URL, so you can use several at once in different Browser sources. The connection settings are the same for all profiles, and **Reset this profile** only resets the open one.

Online the URLs look like `https://ytw.example.com/overlay/AbC123…/k3v9qa`. Renaming a profile keeps its URL. If you delete a profile, OBS shows the **Default** profile in its place. Your settings from before profiles existed are the **Default** profile, and its URL is the same as before.

Did your OBS URL or extension key end up on stream? Click **New OBS URL** or **New key** under **Connection**. The old one stops working right away.

## Compact version

Every theme also has a **compact** version, a slim one-line bar where the progress runs around the cover:

<p align="center">
  <img src="docs/compact.png" alt="Compact versions of the Liquid glass and Vinyl themes">
</p>

Most themes take their colors from the album cover. The game, racing and `pinkribbon` themes use their own colors, so their card looks the same with every cover. `pinkribbon` is a light pink card with the pink ribbon of breast cancer awareness. In `iracing` the equalizer looks like the shift lights of a sim-racing wheel: green, yellow, red and blue LEDs. `macos` is a dark macOS window with the three window buttons in the title bar. `wow` follows the WowWatchr overlay: a dark card with a yellow ring around the cover, a thin line above the equalizer and a yellow progress bar. `rocket` looks like a Rocket League HUD: the equalizer is split into the two teams, blue on the left and orange on the right with a grey bar in the middle, and the progress fills up like the boost meter. In the compact version the boost meter runs around the cover and the edge is blue and orange.

The cover is always square. If the text next to it runs taller, as with some theme fonts, the cover grows with it.

## All options

The editor writes these for you. If you prefer, add them to the OBS URL yourself, starting with `?` and joined with `&`, for example `http://127.0.0.1:8974/?theme=vinyl&compact=1`. On the online server, options in the URL replace the ones saved in the editor.

**Look**

| Option | Example | What it does |
|---|---|---|
| `theme` | `?theme=vinyl` | `classic` (default), `glass`, `vinyl`, `retro`, `truedamage`, `lol`, `cs`, `faceit`, `iracing`, `f1`, `pinkribbon`, `macos`, `wow` or `rocket` |
| `compact` | `?compact=1` | Slim one-line version |
| `width` | `?width=700` | Width of the card in pixels: the big card (default 560, `faceit` 420) or, with `compact=1`, the compact bar (default 460). Long names scroll inside. Make the OBS width bigger by the same amount |
| `scale` | `?scale=1.5` | Make everything bigger or smaller (0.3 to 3). Multiply the OBS width and height by the same number |
| `card` | `?card=0` | No background and no shadow, just the content. Frames around the cover stay |
| `shadow` | `?card=0&shadow=1` | Keep the soft shadow under the cover when the card is off |
| `textShadow` | `?card=0&textShadow=1` | Soft dark shadow behind the text when the card is off. Helps on light backgrounds |
| `still` | `?still=1` | No animations: no equalizer, no scrolling text, no spinning record |

**Colors and text**

| Option | Example | What it does |
|---|---|---|
| `accent` | `?accent=00e5ff` | Your own main color instead of one from the cover |
| `accent2` | `?accent2=ffb000` | Second color for gradients, used with `accent` |
| `text` | `?text=ffffff` | Title color |
| `bg`, `bgAlpha` | `?bg=101218&bgAlpha=0.6` | Background color and how see-through it is (0 to 1) |
| `radius` | `?radius=4` | Corner rounding in pixels |
| `font` | `?font=Poppins` | Any font from [Google Fonts](https://fonts.google.com) |
| `label` | `?label=On+air` | Text instead of "Now Playing" |
| `showLabel` | `?showLabel=0` | Hide that text |

**What to show**

| Option | Example | What it does |
|---|---|---|
| `album`, `cover`, `eq`, `progress` | `?album=0` | Set to `0` to hide the album name, cover, equalizer or progress bar. Each one on its own: without the cover the equalizer stays as tall as before |
| `bars` | `?bars=24` | Number of equalizer bars (default 32) |
| `hidePaused` | `?hidePaused=1` | Hide the overlay while the music is paused |
| `demo` | `?demo=1` | Show demo songs instead of your music, for testing |

**Connection**

| Option | Example | What it does |
|---|---|---|
| `obs` | `?obs=1` | Get the music from the browser extension through OBS WebSocket |
| `port` | `?obs=1&port=4455` | OBS WebSocket port (default 4455) |
| `pw` | `?obs=1&pw=abc123` | OBS WebSocket password |

## Troubleshooting

The extension and the sign-in page come in English, German, Russian, French and Spanish: the extension follows your browser's language, the sign-in page the language of the editor. The messages below are the English ones.

- **The extension says "Server not reachable":** check the address in the extension (with `https://`), that the server is running (`docker compose ps`) and that **Websockets Support** is on in Nginx Proxy Manager.
- **The extension says "Wrong key":** copy the key again from the editor under **Connection**. After **New key** the old one no longer works.
- **The extension says "Enter the server address":** choose **OBS WebSocket** in the extension if you don't use a server.
- **The extension says "OBS not reachable":** check that OBS is open and that **Enable WebSocket server** is ticked under Tools → WebSocket Server Settings, with the same port as in the extension.
- **The extension says "Wrong password":** copy the password again from **Show Connect Info** in OBS. If authentication is off in OBS, leave the password empty.
- **The sign-in page says sign-in is not set up:** put `ADMIN_PASSWORD` into `.env` and restart the server (`docker compose restart`).
- **Nothing shows up in OBS (online):** open the OBS URL in your browser. If it says "Not found", copy the URL again from the editor.
- **Nothing shows up in OBS (OBS WebSocket):** check that the OBS URL has `obs=1` and the same password, and that **Local file** is unticked. Reload YouTube Music.
- **Nothing shows up in OBS (local server):** check that the server window is still open, and that the extension shows **Connected to the server** or the userscript is on for music.youtube.com (the Tampermonkey icon shows a "1" on that tab). Reload YouTube Music.
- **The equalizer moves but not with the music:** click once on the YouTube Music page.
- **You use another YouTube Music extension with its own sound (EQ, crossfade, e.g. Velvetone):** YoutubeWatchr then leaves the audio alone and shows the sound after that extension's EQ. Update the extension or userscript to 1.1.4 or newer and reload YouTube Music.
- **YouTube Music goes quiet:** click once on the page. If it stays quiet, turn the extension or userscript off, reload, and open an issue.
- **Port 8974 is already in use:** set another port, for example `PORT=9000` in `.env` (on Windows without `.env`: `set PORT=9000` before `npm start`), and use the same port in the extension or at the top of the userscript.

## Updating

```bash
git pull
docker compose restart   # or run npm start again
```

Your keys and saved settings live in `data/` and are kept. Reload the extension on `chrome://extensions` after an update.

## How it works

```
Online:          YouTube Music tab  ──▶  your YoutubeWatchr server (https, login)  ──▶  OBS Browser Source (/overlay/<key>)
OBS WebSocket:   YouTube Music tab  ──▶  OBS WebSocket (built into OBS)            ──▶  OBS Browser Source (overlay.html?obs=1)
Local server:    YouTube Music tab  ──▶  server.js on your computer               ──▶  OBS Browser Source (http://127.0.0.1:8974/)
```

The extension (or the userscript) reads the song info from the YouTube Music page and measures the audio with the browser's Web Audio API. It sends both to the YoutubeWatchr server over a WebSocket (the userscript over HTTP), which passes them on to the overlay, or as an OBS WebSocket custom event that the overlay listens for. `server.js` has no dependencies. Online, the editor needs a login (one account from `.env`, signed cookie, locked for 15 minutes after 10 wrong tries), the extension needs its key, and the overlay is only reachable with its secret URL. The cover is loaded straight from YouTube Music.
