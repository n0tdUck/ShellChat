# ShellChat (CMD Bridge for Microsoft Edge)

Run cmd.exe commands on Windows PCs from a WebSocket chat room. The repo has two Edge extensions, a native messaging host that connects them to cmd.exe, and the chat server:

- **`server-extension/`**: the full app. The toolbar button opens a tab with two features, switched with the tab bar at the top:
  - **Terminal**: type commands into cmd.exe and see the output.
  - **Chat**: real-time chat rooms. Anyone in the room can run commands with `/cmd` and see the output in the chat.
- **`client-extension/`**: a headless version with no page. It runs in the extension's background service worker. When Edge starts, it opens a cmd.exe session, joins the chat room by itself and runs every `/cmd` sent to the room. The toolbar button only shows the state and switches commands on/off.
- **`host/`**: the native messaging host (Python) that both extensions use to talk to cmd.exe.
- **`server/`**: the chat server (Node.js). `render.yaml` deploys it to Render for free.

```
 controller PC                                                    controlled PC(s)
 server-extension                                                 client-extension
 ┌───────────────┐                                                ┌──────────────────┐
 │ Chat tab      │──WebSocket──►  chat server (Node.js)  ◄─WebSocket──│ chat.js          │
 │   ▲ bridge.js │               /cmd in, 💻 output out              │   ▲ bridge.js    │
 │ Terminal tab  │                                                │ terminal.js      │
 └──────┬────────┘                                                └────────┬─────────┘
        │ connectNative                                                    │ connectNative
   cmd_host.py ── cmd.exe                                          cmd_host.py ── cmd.exe
```

**Every PC in the room with commands on runs every `/cmd`** and posts its own output. Commands are on by default in the client-extension and off by default in the server-extension, so the controller PC only drives the clients unless you switch **Commands** on in its Chat tab.

**Chat features:** multiple rooms, user list, typing indicator, last 50 messages of history for people who join late,
auto-reconnect with backoff, clickable links, light/dark theme, optional shared access key, rate limiting,
heartbeat to drop dead connections.

### Folders

```
ShellChat/
├── server-extension/          # Full app with a page (Manifest V3, version 1.1)
│   ├── manifest.json
│   ├── background.js          # toolbar button opens app.html in a new tab
│   ├── app.html / app.css     # the page and its tab bar
│   ├── tabs.js                # tab switching, unread badge, Alt+1 / Alt+2
│   ├── terminal.js / .css     # Terminal tab (native messaging client)
│   ├── chat.js / .css         # Chat tab (WebSocket client)
│   ├── bridge.js              # /cmd: connects the chat to the terminal
│   ├── terminal.html          # old entry point, redirects to app.html
│   └── icons/
├── client-extension/          # Headless agent (Manifest V3, version 1.2)
│   ├── manifest.json
│   ├── background.js          # service worker: starts everything, toolbar badge and button
│   ├── terminal.js            # cmd.exe session through the native host
│   ├── chat.js                # joins the room automatically (defaults + saved settings)
│   ├── bridge.js              # /cmd: connects the room to cmd.exe
│   ├── icons/
│   └── app.html, *.css, tabs.js, terminal.html   # left over from the page version, not used
├── host/                      # Native messaging host (Python)
│   ├── cmd_host.py / cmd_host.bat
│   ├── com.example.cmd_bridge.json
│   └── install.bat / uninstall.bat
├── server/                    # Chat server: Node.js WebSocket server (uses the `ws` package)
│   ├── package.json / package-lock.json
│   └── server.js
└── render.yaml                # one-click deploy of server/ to Render
```

---

## Requirements

- Windows with Microsoft Edge, on every PC that runs one of the extensions
- Python 3 on PATH, for the native host (from python.org, with "Add python.exe to PATH" ticked)
- Node.js 18 or newer, only if you run the chat server yourself (`winget install OpenJS.NodeJS.LTS`)

---

## 1. Setup

Both extensions use the same `key` in `manifest.json`, so they get the same extension ID, `dhjefkhidmehfbbnbbpgbkakbhfjpiel`, and both work with the same native host. Because the ID is the same, **load only one of them per Edge profile**.

### Native host (on every PC)

1. Put the `ShellChat` folder somewhere permanent. Don't move it after step 2. (If you do, run `install.bat` again.)
2. Double-click `host\install.bat`. This registers the native host for your Windows user.

### Controller PC: server-extension

1. Open `edge://extensions`, turn on **Developer mode**, click **Load unpacked**, and pick the `server-extension` folder.
2. Check the extension ID is `dhjefkhidmehfbbnbbpgbkakbhfjpiel`. It already matches `allowed_origins` in the host manifest.
3. Fully restart Edge (see [Troubleshooting](#5-troubleshooting) if it keeps running in the background), then click the CMD Bridge toolbar button.

### Controlled PC: client-extension

1. Load the `client-extension` folder the same way (**Developer mode → Load unpacked**).
2. Fully restart Edge. The extension starts by itself; there's nothing to open.
3. Check the toolbar badge (pin the CMD Bridge button so it stays visible):

| Badge | Meaning |
|---|---|
| **ON** (red) | In the room, and anyone in it can run commands on this PC. Click to turn commands off. |
| *(none)* | In the room with commands off (click to turn them on), or not in a room (click to join). |
| **…** | Joining or reconnecting. A sleeping Render server can take about a minute. |
| **!** (orange) | Joining failed. Hover for the reason, click to try again. |

Hover the button for details: room, nickname, how many people are in the room, and whether cmd.exe is running.

Out of the box it joins **`lobby`** on the default server and key that are set in `client-extension\chat.js` (`DEFAULT_SERVER_URL`, `DEFAULT_TOKEN`), with a random nickname such as `SwiftOwl123` that stays the same across restarts. Commands switch **on** every time it joins.

**Changing its settings.** There's no settings page. On `edge://extensions`, click **service worker** on the CMD Bridge card to open its DevTools, then in the **Console**:

```js
chrome.storage.local.set({ room: 'myroom', name: 'Office-PC' })
// also: serverUrl ('wss://…' or 'ws://localhost:8080'), token (access key)
```

It rejoins with the new values straight away. Blank or missing values go back to the defaults. The same console shows its log: joins, `[chat] Name: command` lines, and errors.

**Staying connected.** The service worker sends a chat ping every 20 seconds, which keeps the worker alive and keeps a free Render server awake. An alarm every 30 seconds restarts the worker if Edge ever stops it. After a lost connection it keeps retrying with backoff (up to 30 seconds apart) forever. If the native host can't start, or cmd.exe exits, send `/cmd-restart` in the room.

> After you change either extension's code, click **Reload** on its card in `edge://extensions`. For the server-extension, also close and reopen the CMD Bridge tab.
> To debug the server-extension's page, right-click inside it and choose **Inspect**.

### Chat server (quick start, on your own PC)

```powershell
cd ShellChat\server
npm install
npm start
```

You should see `Chat server listening on ws://localhost:8080`.
Check it in a browser: <http://localhost:8080/health> should print `ok`.

Then open the **Chat** tab, enter the server URL `ws://localhost:8080`, a nickname and a room, and click **Join room**.
To let people on other computers join, see [Hosting the chat server](#3-hosting-the-chat-server).

To test both extensions on one PC, use two Edge profiles: load the server-extension in one and the client-extension in the other.

---

## 2. Using it

### Server-extension page

- Click **Terminal** / **Chat** in the tab bar, press **Alt+1** / **Alt+2**, or focus the tab bar and use the Left/Right arrow keys. The page remembers the last tab you used.
- While Chat is in the background, its tab shows a count of new messages (also in the browser tab title). While Terminal is in the background, a dot means new output arrived.
- Switching tabs only hides the other feature, so the cmd.exe session and the chat connection both keep running.

#### Terminal

- Type a command and press Enter. Up/Down cycles through history.
- **Restart** ends the session (including anything still running in it) and starts a fresh one.
- Ctrl+C can't be passed through pipes, so use Restart to stop a long-running command.
- Interactive full-screen programs (`edit`, `more` paging, password prompts) won't behave as in a real console.

#### Chat

- Enter the server URL (e.g. `ws://localhost:8080` or `wss://your-server`), a nickname, a room, and the access key if the server has one. Your settings are saved.
- Enter sends, Shift+Enter adds a new line. The people button shows who is in the room; the arrow button leaves it.
- If your nickname is taken, you get a suffix like `Duc (2)`.

### Running commands from the chat

Commands switch off whenever a room is left.

- **server-extension:** **off by default.** Click **Commands** in the chat header to switch them on for that visit. A red banner (and a *Chat control ON* label in the Terminal tab) shows while they're on.
- **client-extension:** **on by default**, every time it joins a room. The toolbar badge shows **ON**. Click the button to switch off.

Then anyone in the room can send:

| Message | What happens |
| --- | --- |
| `/cmd dir` | Runs `dir` in cmd.exe on every PC in the room with commands on. Several lines run as several commands. |
| `/cmd-restart` | Restarts cmd.exe. Use it to stop something like `ping -t`, since Ctrl+C can't be sent. Also starts cmd.exe if it wasn't running. |

- When commands switch on, that PC posts a 💻 notice to the room listing these commands.
- Output is posted back to the room as messages starting with 💻, shown in a monospace bubble. It's sent in pieces of up to 1,900 characters, spaced about 1.3 s apart to stay under the server's limit of 10 messages per 10 s. After 12 pieces it's cut off with a note. With several client PCs in a room, each posts its own output, so nicknames tell you which PC said what.
- It's one cmd.exe session per extension: `cd`, environment variables and running programs carry over between commands.
- server-extension only: each chat command shows up in the Terminal tab in yellow, as `[chat] Name: command`. Commands you type in the Terminal tab yourself stay private: typing one stops the forwarding of output to the room until the next `/cmd`.
- Only messages that arrive while the switch is on run. Old `/cmd` messages that the server replays when you join or reconnect never run.
- To change the default, set `ON_BY_DEFAULT` in that extension's `bridge.js`.
- If the server is not on this PC and there's no access key, commands stay off and the extension explains why (in the chat, or in the client-extension's service worker console).

Read [Security](#6-security) before using this on a server other people can reach.

---

## 3. Hosting the chat server

### Configuration

The server reads environment variables:

| Variable     | Default         | Meaning |
|--------------|-----------------|---------|
| `PORT`       | `8080`          | TCP port to listen on |
| `HOST`       | all interfaces  | Set `127.0.0.1` when the server sits behind a reverse proxy, so the raw port isn't reachable from outside |
| `CHAT_TOKEN` | *(empty)*       | Shared access key. If set, clients must enter it in the **Access key** field. **Required for chat commands** on any server that isn't on this PC |

PowerShell example:

```powershell
$env:PORT = "9000"; $env:CHAT_TOKEN = "my-long-random-key"; npm start
```

Generate a good random key:

```powershell
node -e "console.log(require('crypto').randomBytes(24).toString('base64url'))"
```

If you run your own server, point the client-extension at it: either set `serverUrl` and `token` in its console (see [Controlled PC](#controlled-pc-client-extension)), or change `DEFAULT_SERVER_URL` and `DEFAULT_TOKEN` in `client-extension\chat.js` before loading it.

### Choosing how to host it

Pick the option that matches who needs to connect.

| Who chats | Option | Cost | URL people enter |
|---|---|---|---|
| Just you (testing) | **A. Local** | free | `ws://localhost:8080` |
| People on the same Wi-Fi/office network | **B. LAN** | free | `ws://192.168.x.x:8080` |
| Friends over the internet, while your PC is on | **C. Cloudflare quick tunnel** | free | `wss://<random>.trycloudflare.com` |
| Anyone, your PC can be off | **D. Render free tier** ⭐ | free, no card | `wss://<name>.onrender.com` |
| Long-term, always on | **E. VPS + HTTPS reverse proxy** | free on Oracle Cloud, otherwise ~$4–6/month | `wss://chat.yourdomain.com` |

> **Use `wss://` (TLS) whenever traffic crosses the internet.** Plain `ws://` sends messages, commands, command output and the access key unencrypted.

### A. Local

Covered by the [quick start](#chat-server-quick-start-on-your-own-pc) above.

### B. LAN (same network)

1. Start the server as in the quick start.
2. Find your PC's IP address: run `ipconfig` and look for **IPv4 Address** (e.g. `192.168.1.42`).
3. Allow the port through Windows Firewall. Run this in **PowerShell as Administrator**:

   ```powershell
   New-NetFirewallRule -DisplayName "WebSocket Chat 8080" -Direction Inbound -Protocol TCP -LocalPort 8080 -Action Allow -Profile Private
   ```

   Your Wi-Fi must be set to the **Private** network profile (Settings → Network & internet → Wi-Fi → your network).
4. Everyone enters `ws://192.168.1.42:8080` (your IP) as the server URL.

Set `CHAT_TOKEN` first if you want chat commands: from another computer's point of view this server isn't local, so commands need a key.

### C. Internet, quick: Cloudflare quick tunnel (no router setup)

This gives your local server a temporary public HTTPS address, so WSS works with no domain or certificate.

```powershell
winget install --id Cloudflare.cloudflared
# with the chat server already running in another terminal:
cloudflared tunnel --url http://localhost:8080
```

It prints a URL like `https://quiet-river-1234.trycloudflare.com`.
Everyone uses **`wss://quiet-river-1234.trycloudflare.com`** (`https` becomes `wss`).
The URL changes each time you restart the tunnel, and anyone who has it can connect, so set `CHAT_TOKEN`.
For a permanent address, create a named tunnel on your own domain (see Cloudflare's Tunnel docs).
`ngrok http 8080` works the same way.

### D. Free cloud hosting on Render (no credit card)

[Render](https://render.com)'s free web service runs the server in the cloud with HTTPS/WSS set up for you.
The repo includes a `render.yaml` Blueprint, so deploying takes a few clicks.

**What "free" means here** (per [Render's free-tier docs](https://render.com/docs/free)):

- The service **sleeps after 15 minutes without incoming traffic** and takes **about a minute to wake up**.
  - While anyone is in a room, the extensions send a small keepalive message (server-extension every 4 minutes, client-extension every 20 seconds), so the server stays awake.
  - When someone joins a sleeping server, the server-extension's Chat tab shows "waking up" and keeps retrying for up to 90 seconds. The client-extension keeps retrying until it gets in.
- 750 free instance hours per month. That's enough for one service running 24/7.
- Chat history is lost whenever the service sleeps, restarts, or redeploys (it's kept in memory only).

**1. Put the repo on GitHub.** Create an empty repository on github.com (private is fine), then in the `ShellChat` folder:

```powershell
git remote add origin https://github.com/YOUR-USERNAME/ShellChat.git
git push -u origin master
```

**2. Pick a region.** `render.yaml` uses `singapore`. If most of your users are elsewhere, change it to the closest of
`oregon`, `ohio`, `virginia` or `frankfurt` *before* the first deploy. The region can't be changed later.

**3. Deploy.** Sign up at [render.com](https://render.com) with your GitHub account, then go to **New → Blueprint**.
Pick your repository and click **Deploy Blueprint**. Wait until the service shows **Live** (the first build takes 1–3 minutes).

**4. Check it.** Open `https://websocket-chat-xxxx.onrender.com/health` (your service's URL is at the top of its page). It should show `ok`.

**5. Get the access key.** Render generated a random `CHAT_TOKEN` for you: open the service, go to **Environment**, and reveal/copy `CHAT_TOKEN`.
Share it only with people you want in the chat. With commands on, everyone who has it can run commands on every PC in the room.

**6. Connect.** In the Chat tab, use the server URL **`wss://websocket-chat-xxxx.onrender.com`** (`wss://` and no port) and paste the access key. Point the client-extension at the same URL and key.

**Updating:** push to the branch Render deploys from, and it redeploys automatically. Connected chats drop for a moment and reconnect by themselves.

<details>
<summary>Without the Blueprint (manual setup)</summary>

**New → Web Service** → pick the repo, then set:

- **Root Directory:** `server`
- **Build Command:** `npm ci --omit=dev`
- **Start Command:** `node server.js`
- **Instance Type:** Free
- **Environment variables:** `HOST` = `0.0.0.0`, `CHAT_TOKEN` = a random key
- **Health Check Path** (under Advanced): `/health`
</details>

<details>
<summary>Other free options and why they're not the default</summary>

- **Oracle Cloud Always Free:** a real Linux VM that is always on, with no sleeping. Set it up with option E below.
  - Signing up needs a credit card for identity verification.
  - You'll want a free domain for HTTPS, for example from DuckDNS.
  - Oracle [may reclaim idle Always Free instances](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm): CPU, network (and on Arm shapes, memory) use under 20% for 7 days. A quiet chat server can meet that rule.
- **Cloudflare Tunnel from your own PC** (option C) is free but only works while your PC is on.
- **No longer free for new accounts:** Fly.io (short trial only), Railway (one-time trial credit, then $1/month of credit),
  Koyeb (needs a card and a $29 pre-authorization since Feb 2026), Heroku. Glitch stopped hosting projects in 2025.
</details>

### E. Production: Linux VPS + Caddy (automatic HTTPS)

This assumes an Ubuntu/Debian VPS and a domain such as `chat.example.com` whose DNS **A record** points at the VPS's IP.

**1. Install Node.js and copy the server**

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt-get install -y nodejs
sudo mkdir -p /opt/edge-websocket-chat
# copy the server/ folder from your PC, e.g.:  scp -r server user@your-vps:/tmp/  then:
sudo cp -r /tmp/server /opt/edge-websocket-chat/
cd /opt/edge-websocket-chat/server && sudo npm ci --omit=dev
```

**2. Run it as a service (systemd)** so it starts on boot and restarts if it crashes.

```bash
sudo useradd --system --no-create-home chat
sudo nano /etc/systemd/system/chat.service
```

```ini
[Unit]
Description=WebSocket chat server
After=network.target

[Service]
User=chat
WorkingDirectory=/opt/edge-websocket-chat/server
ExecStart=/usr/bin/node server.js
Environment=PORT=8080
Environment=HOST=127.0.0.1
Environment=CHAT_TOKEN=replace-with-your-random-key
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now chat
sudo systemctl status chat        # should be "active (running)"
journalctl -u chat -f             # live logs (joins/leaves)
```

**3. Put Caddy in front for HTTPS/WSS.** Caddy gets and renews a Let's Encrypt certificate automatically and proxies WebSockets with no extra settings.

```bash
sudo apt-get install -y caddy
sudo nano /etc/caddy/Caddyfile
```

```caddyfile
chat.example.com {
    reverse_proxy 127.0.0.1:8080
}
```

```bash
sudo systemctl reload caddy
```

**4. Open the firewall** for web traffic only (port 8080 stays private because `HOST=127.0.0.1`):

```bash
sudo ufw allow OpenSSH
sudo ufw allow 80,443/tcp
sudo ufw enable
```

**5. Test:** <https://chat.example.com/health> prints `ok`. In the Chat tab, use **`wss://chat.example.com`**.

<details>
<summary>Using nginx instead of Caddy</summary>

WebSockets need the `Upgrade`/`Connection` headers forwarded. Get a certificate with `sudo certbot --nginx -d chat.example.com`.

```nginx
server {
    listen 443 ssl;
    server_name chat.example.com;
    # ssl_certificate / ssl_certificate_key lines are added by certbot

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_read_timeout 120s;   # server pings every 30s, so idle sockets stay open
    }
}
```
</details>

<details>
<summary>Keeping it running on Windows instead</summary>

Use [pm2](https://pm2.keymetrics.io/):

```powershell
npm install -g pm2
cd ShellChat\server
$env:CHAT_TOKEN = "your-key"; pm2 start server.js --name chat
pm2 save
```

For start-on-boot on Windows, use the `pm2-windows-startup` package or a Task Scheduler task that runs `pm2 resurrect` at logon.
For internet access, combine it with option C (Cloudflare Tunnel) rather than opening router ports.
</details>

---

## 4. Message protocols

### Chat (WebSocket)

All frames are JSON text. You can use it to write other clients (web page, mobile app, bot).

| Direction | Message | Notes |
|---|---|---|
| client → server | `{"type":"join","name":"Duc","room":"lobby","token":"…"}` | Must be the first message, within 10 s. `token` only if `CHAT_TOKEN` is set |
| client → server | `{"type":"message","text":"hello"}` | Max 2000 characters, max 10 messages per 10 s |
| client → server | `{"type":"typing"}` | Relayed to others at most once per second |
| client → server | `{"type":"ping"}` | Keepalive. No reply. Keeps free hosts from sleeping while people are connected |
| server → client | `{"type":"welcome","you":{id,name,room},"users":[…],"history":[…]}` | Your name may get a suffix like `Duc (2)` if it's taken |
| server → client | `{"type":"message","id","from":{id,name},"text","ts"}` | Also sent back to the sender |
| server → client | `{"type":"system","text":"Alice joined","ts"}` | Join/leave notices |
| server → client | `{"type":"users","users":[{id,name}…]}` | Whenever the room's user list changes |
| server → client | `{"type":"typing","from":{id,name}}` | |
| server → client | `{"type":"error","message":"…"}` | |

Close codes **4000–4099** mean "don't auto-reconnect" (4000 join timeout, 4001 wrong access key).

Chat commands are ordinary `message`s, so the server needs no changes for them: text starting with `/cmd ` or equal to `/cmd-restart` is a command, and text starting with `💻 ` is command output (CMD Bridge never runs those, which prevents loops).

Quick manual test from a terminal:

```powershell
npx wscat -c ws://localhost:8080
> {"type":"join","name":"Tester","room":"lobby"}
> {"type":"message","text":"hi from wscat"}
```

### Native host (Terminal)

Each message is UTF-8 JSON preceded by a 4-byte little-endian length (Edge's native messaging format).

| Direction | Message | Notes |
|---|---|---|
| extension → host | `{"type":"input","data":"dir\r\n"}` | Written to cmd.exe's stdin |
| extension → host | `{"type":"kill"}` | Ends the cmd.exe session and everything it started |
| host → extension | `{"type":"output","data":"…"}` | Text from cmd.exe's stdout/stderr |
| host → extension | `{"type":"error","data":"…"}` | Problem inside the host |
| host → extension | `{"type":"exit","code":0}` | cmd.exe has exited |

---

## 5. Troubleshooting

### Native host / Terminal

| Message | Cause |
| --- | --- |
| Specified native messaging host not found | `install.bat` not run from this folder, folder moved after installing, or Edge not fully restarted |
| Access to the specified native messaging host is forbidden | Extension ID doesn't match `allowed_origins` in `host\com.example.cmd_bridge.json` |
| Native host has exited | The host started but quit. Open `host\host.log` to see why (usually Python not installed, or only the Microsoft Store placeholder) |

For the client-extension, these messages appear in its service worker console, and the button's tooltip says cmd.exe is not running.

- **Check the registration:** `reg query "HKCU\Software\Microsoft\Edge\NativeMessagingHosts\com.example.cmd_bridge" /ve` should print the full path of `host\com.example.cmd_bridge.json` in this folder.
- **No `host\host.log` at all** means Edge has never started the host from this folder: run `install.bat` here.
- **Fully restarting Edge:** closing the windows isn't always enough. End every "Microsoft Edge" process in Task Manager, or turn off **Startup boost** and **Continue running background extensions and apps** in `edge://settings/system`. (The client-extension only runs while Edge is running, so on controlled PCs you may want to leave background running on.)
- On a work computer, check `edge://policy` for `NativeMessagingBlocklist` / `NativeMessagingUserLevelHosts`, which can block this.

### Chat

| Symptom | Fix |
|---|---|
| "Could not connect to ws://…" | Is the server running? Does `/health` load in the browser at the same host and port? |
| Works on your PC but not for others on the LAN | Use your IP, not `localhost`. Add the firewall rule. Make sure the network profile is *Private*. |
| Behind HTTPS/Cloudflare it fails with `ws://` | Use `wss://` (and no `:8080`) when the server is behind TLS. |
| "Invalid access key" | The key must match the server's `CHAT_TOKEN` exactly. |
| Render: joining takes ~1 minute | The free service was asleep. Both extensions retry automatically, so wait for it. |
| Render: build fails at `npm ci` | Make sure `server/package-lock.json` was committed along with `package.json`. |
| Chat shows "Unknown message type: ping" | The server is an older copy. Restart or redeploy it with the current `server.js`. |
| Port already in use | Another program uses 8080. Start with `$env:PORT="9000"; npm start` and connect to `:9000`. |

### Client-extension

| Symptom | Fix |
|---|---|
| Badge shows **!** | Hover for the reason (wrong key, bad URL). Fix the setting in the service worker console, or click the button to retry. |
| Badge stays **…** | It can't reach the server. Check `serverUrl` and that `/health` loads. A sleeping Render server takes about a minute. |
| It never shows up in the room | Edge isn't running, or the extension is disabled. Check `edge://extensions` and the service worker console. |
| You can't find it in the user list | Its nickname is random unless you set `name`. Check the button's tooltip for the name it's using. |

### Chat commands

| Symptom | Fix |
|---|---|
| "Commands need an access key" and the switch stays off | The server isn't on this PC and there's no key. Start the server with `CHAT_TOKEN`, then rejoin with that key. |
| `/cmd` messages do nothing | Check commands are on (**Commands ON** in the chat header, **ON** on the client's badge). It must start with `/cmd ` (with a space). Old messages from before joining never run. |
| "cmd.exe isn't running" | That PC's native host is disconnected. Send `/cmd-restart` (or click **Restart** in the Terminal tab), and see the Native host table above if it fails. |
| Output stops with "Output truncated" | The command printed more than 12 messages' worth. Narrow it down (e.g. `dir /b`, `findstr`) or run it in the Terminal tab. |
| "You are sending messages too fast" | Several PCs (or you) posted while output was being sent. Output is already spaced out; wait a few seconds. |
| Your own PC runs the commands too | Commands are switched on in the server-extension's Chat tab. Click **Commands ON** in the chat header to switch them off. |

---

## 6. Security

**The native host.** Anything that can talk to this host can run any command as you. Only the extensions' ID is allowed in `allowed_origins`. Don't add content scripts or `externally_connectable` that forward messages from web pages to the host, or a website could run commands on your computer.

**The chat.** Both extensions receive text from other people over the network. Chat messages are only ever rendered as text (never HTML). They reach cmd.exe **only** while commands are switched on, and only messages starting with `/cmd`. The client-extension switches commands on whenever it joins a room (the server-extension starts with them off), and while they're on, everyone in the room can do anything on that PC that its user can.

**The client-extension is a remote shell.** It joins a room by itself every time Edge starts, with commands on, and nobody needs to be at the PC. Install it only on PCs you own or are allowed to administer, and with the knowledge of the people who use them. In particular:

- `client-extension\chat.js` has a default server URL and access key built in. **Anyone who has a copy of this folder (or this repo) has that key** and can join the default room. Before giving the extension to anyone or pushing the repo somewhere others can read it, change `DEFAULT_TOKEN` (and preferably the server's `CHAT_TOKEN`) to a new key, and keep the repo private.
- Change the default room from `lobby` to a private, hard-to-guess name.

**For both extensions:**

- Use a server with an access key (`CHAT_TOKEN`), and `wss://` if it's on the internet. The switch refuses to turn on without a key unless the server is on this PC.
- Treat the access key like a password to every PC in the room. Share it only with people you'd let sit at those keyboards, and change it (and restart the server) if it leaks.
- Nicknames aren't verified; anyone with the key can pick any name.
- Command output is posted to the whole room and kept in the server's 50-message history, so avoid commands that print secrets.

---

## 7. Limitations and ideas for later

- **Chat history is in memory.** It is lost when the server restarts or the last person leaves a room. Add SQLite or Redis to keep it.
- **No user accounts.** `CHAT_TOKEN` is one shared password, and nicknames are not reserved. For real identities, add login (for example OAuth) and issue per-user tokens; then chat commands could be limited to specific people.
- **No targeting.** Every `/cmd` runs on every PC in the room with commands on. Use one room per PC, or add a `/cmd @name …` form to `bridge.js`.
- **No settings page for the client-extension.** Settings are changed from the service worker console. An options page would make this easier.
- **server-extension: everything lives in the CMD Bridge tab.** Closing the tab ends its cmd.exe session and disconnects the chat. Each tab has its own session and connection, so keep only one tab joined if you use commands.
- **Both extensions share one ID**, so they can't be loaded side by side in one Edge profile. Give one of them a different `key` (and add its ID to `allowed_origins`) to change that.
- **One server process.** To run several instances behind a load balancer, broadcast through Redis pub/sub.
- **Publishing:** to install without Developer mode, submit to the Edge Add-ons store through Microsoft Partner Center (a remote-shell extension like the client-extension is unlikely to pass review).

---

## Uninstall

Run `host\uninstall.bat` and remove the extension from `edge://extensions`. Stop the chat server if you run it (Ctrl+C, `pm2 delete chat`, or delete the Render service).

## Updating from 1.1 (single `extension` folder)

The old `extension` folder is now `server-extension` (unchanged). Remove the old extension in `edge://extensions` and load `server-extension` (or `client-extension`) instead. The extension ID doesn't change, but the host is registered by folder path, so run `host\install.bat` again if the folder moved.
