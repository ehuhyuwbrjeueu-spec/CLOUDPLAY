# CloudPlay starter

CloudPlay is a responsive browser gaming hub / installable PWA starter. It includes two small games that run locally in the browser:
- Neon Runner
- Lightning Tap

## Run locally
1. Extract `cloudplay-starter.zip`.
2. Open the folder in a code editor, or serve it with a local static server.
3. For the easiest test, use VS Code Live Server, or run `python -m http.server 8000` in this folder.
4. Open `http://localhost:8000`.

The service worker/PWA install works when served over HTTPS or localhost. Opening `index.html` directly may prevent PWA features.

## Free web hosting
### GitHub Pages
1. Create a GitHub account and a new public repository named `cloudplay`.
2. Upload the contents of this folder (not the ZIP itself).
3. Open repository Settings -> Pages.
4. Under Build and deployment, select Deploy from a branch, choose `main` and `/ (root)`, then Save.
5. Wait for deployment and open the Pages URL shown there.
6. On Android Chrome, open the URL -> menu (⋮) -> Add to Home screen / Install app.

Alternative: Cloudflare Pages can host this static project. Create a Pages project, connect the Git repository, choose no framework, and leave build command blank; set output directory to `/`.

## Important: what this starter does and does not do
This is a working browser-game hub. The included games execute on the player's device. It is not yet remote PC/game streaming.

For real cloud gaming, you need:
- A game host with a supported GPU and permission/licensing to run each game.
- A streaming stack such as Sunshine on the host plus Moonlight clients, or a WebRTC-based game streaming solution with a browser-compatible client.
- A signaling service, authentication, session management, TURN/STUN networking, and adequate upload bandwidth.
- Secure access controls so users can only start sessions on machines they are authorized to use.

A free static host can serve the website but cannot provide always-on GPU streaming. GPU hosts are usually paid or limited trial services. Do not expose a game host or remote desktop port directly to the public internet.

## Next development steps
1. Add accounts and a database for profiles and saved game lists.
2. Add an authenticated session API.
3. Deploy signaling/session services on a backend host.
4. Connect a GPU host and a browser-compatible WebRTC streaming client.
5. Test latency, controller input, mobile touch controls, and access permissions.
