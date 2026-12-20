# Tiny Block Builder Web

A browser-playable version of Tiny Block Builder 0.0.5. It is a static site: no build step, server, or external game assets are required.

## Run locally

Open `index.html` in a modern browser. If the browser restricts local storage for file URLs, serve this folder with a local static web server.

## Publish with GitHub Pages

Create a GitHub repository and upload the contents of this folder to its root. In the repository settings, choose **Pages** and set the source to **GitHub Actions**. The included workflow deploys `index.html` whenever changes are pushed to the `main` branch.

## Controls

- `WASD` or arrow keys: move
- `X`: mine ahead; `T`: switch axe/pickaxe
- `B` or **Place**: place the selected material ahead
- Right-click a tile: place selected material; left-click: mine
- `1`–`6`: select wood, stone, dirt, crafting table, planks, or stone brick
- `C`: crafting; `I`: inventory; `F1`: settings; `Esc`: close a panel
- **How to play** or `H`: open the in-game controls and crafting guide
- **Save JSON** downloads a backup and saves in this browser. **Load JSON** imports a backup.

The browser save is kept in local storage on the current device. It is separate from the Windows executable's save file. JSON saves from the Windows v2, v3, and v4 game are supported.

## License

This project is released under the MIT License. See [LICENSE](LICENSE) for details.
