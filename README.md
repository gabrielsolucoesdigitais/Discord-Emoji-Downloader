# Discord Emoji Downloader

> Export every emoji and sticker from any Discord server into a single ZIP file.

A clean, client-side tool that authenticates with your Discord user token, fetches the
emoji and sticker list for a server you're a member of, and packages the original image
files into a downloadable ZIP archive — all in your browser.

**[Live website →](https://thatiemsz.github.io/Discord-Emoji-Downloader)**

## Features

- 🎨 Download all custom emojis (static PNG & animated GIF)
- 🖼️ Download all stickers
- 📦 Everything packed into one organized ZIP file
- 🔒 Runs entirely in your browser — your token never leaves your device
- 🌍 Multi-language via integrated translation
- 📱 Responsive, installable PWA

## Usage

1. Open the [website](https://thatiemsz.github.io/Discord-Emoji-Downloader).
2. Paste your Discord user token (click **(?)** for instructions).
3. Pick a server, choose the emojis/stickers you want, and hit **Submit**.
4. Click **Download** to save the ZIP.

A **Manual** mode is also available: paste a raw guild object (`GET /guilds/:id`)
and it will fetch and pack the emojis/stickers for you.

## Disclaimer

This tool is not affiliated with or endorsed by Discord. Use your user token
responsibly — never share it with anyone.

## Credits

Created by [Tiemen](https://github.com/ThaTiemsz). Sticker support by [@BiffBish](https://github.com/BiffBish).
UI redesign by [gabrielsolucoesdigitais](https://github.com/gabrielsolucoesdigitais).