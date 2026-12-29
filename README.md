# Home Dashboard

A single-file dashboard (`index.html`, no build step) for Home Assistant with:

- **Devices**: every entity from Home Assistant, live over the WebSocket API, grouped by room or type, with search, favorites (★) and filters. Tap lights, switches, fans and helpers to toggle them. Lights get a brightness slider, thermostats get +/−, covers get Open/Stop/Close, locks get Lock/Unlock (unlock needs a second tap), media players get Play/Pause and volume, vacuums get Start/Dock, and scenes and scripts run on tap.
- **Weather**: a Home Assistant weather entity with a 5-day forecast, or Open-Meteo (free, no key) at your home's location.
- **Calendar**: a full month view with event titles, plus today's and upcoming events from your Home Assistant calendars (Google, CalDAV, local and so on).
- **Notes**: a quick list on Home. Tap a note to open it in a pop-up, where you can type or **write by hand** (finger, mouse or stylus, with pressure on pens). Pick a colour per note. Notes are saved in the browser you use.
- **AC**: one panel for every air conditioner and thermostat (Home Assistant `climate` entities). Each zone has a temperature dial with + and −, mode buttons (cool, heat, dry, fan, auto, off, whatever that unit supports), fan speed and a power button. The top bar shows how many zones are running and the average indoor temperature, and has **Set all** to one temperature, **All cool / heat / …** and **All off**.
- **Draw**: a full-screen drawing board with pen, highlighter, eraser, sizes, colours, undo and redo, on paper, grid or chalkboard. It saves itself, and you can save a drawing as a note or download it as a PNG.
- **Photos**: a photo frame slideshow with slow zoom and crossfades, a clock, and full-screen mode. Photos can come from your **NAS through Home Assistant**, **Google Photos**, or uploads from this device. A **photo booth** takes selfies with a 3-2-1 countdown, flash and filters, and adds them to the frame. You can also have the dashboard switch to the photo frame after a few idle minutes.
- **Cameras**: live MJPEG streams from every `camera.*` entity through Home Assistant's camera proxy. Tap one to view it full size.
- **Voice control**: tap the mic, or type into the command bar. Commands go to Home Assistant **Assist**, so anything Assist understands works ("turn off the kitchen lights", "set the thermostat to 21", "what's the temperature in the living room"). Replies are spoken aloud. The dashboard also handles "note buy milk" and "show cameras" itself, and falls back to its own parser for on/off, lock, open/close, scenes and the thermostat if Assist doesn't understand.

Everything fits on one screen without scrolling. The dashboard is split into tabs:

- **Home**: weather, air conditioning (every zone with its target temperature, − / +, power and mode buttons, plus "All off"), notes, and your favorite devices.
- **Devices**: filter by **room** and by **type** (Lights, Switches, Fans, Climate, Locks and so on), together or separately. Tap one type to show only it, tap more to add them, or tap "All types" to clear. Sort by type, by room or A–Z, and search by name. Tiles are sized to fill the screen. When there are more than fit, swipe, use the arrow keys or scroll the mouse wheel to flip pages.
- **Cameras**: every camera, sized as large as the screen allows.
- **Calendar**: a full month with event titles, and the selected day's events beside it.
- **Photos**: photo frame and photo booth.
- **Draw**: drawing board.

On phones, Notes gets its own tab and Home shows the weather and quick controls. Saying or typing "show cameras" or "show calendar" switches tabs, and "show the lights" or "show switches" opens Devices filtered to that type. Switching tabs slides and fades the new page in, the tab highlight glides across, and tiles ripple when tapped. These effects turn off if the device is set to reduce motion. Add `?view=devices` (or `cams`, `cal`) to the address to open a tab directly, which is handy for a wall tablet.

Until you connect it, the dashboard runs on **demo data**, so you can try everything right away.

## Install (recommended: served by Home Assistant)

1. Copy `index.html` to your Home Assistant config folder as `/config/www/dashboard/index.html` (create `www` if it doesn't exist; use the File editor, Samba or Studio Code Server add-on). Restart Home Assistant if `www` was new.
2. Open `http://<your-ha-address>:8123/local/dashboard/index.html`.
3. The first time on each device, the dashboard sends you to Home Assistant's normal sign-in page and then comes straight back, signed in. If you're already signed in to Home Assistant in that browser, it skips this. No URL or token is needed.

(Long-lived tokens still work: put one in Settings if you prefer, for example on a kiosk browser that can't show the sign-in page.)

To show it in the Home Assistant sidebar, go to **Settings → Dashboards → Add dashboard → Webpage** and enter `/local/dashboard/index.html`. Use this relative address rather than `http://<ip>:8123/...`: it then works both at home and through your https domain (a secure page can't embed an http one). Shown inside Home Assistant this way, the dashboard signs in with your Home Assistant session, so it doesn't ask you to sign in at all. After updating `index.html`, add `?v=<anything new>` to that address so browsers don't keep the old copy.

## Older iPads and tablets (lite version)

`lite.html` is a lighter dashboard for older devices (iOS 9 and later): Home (weather, today's calendar, climate, favourites),
Devices, Cameras (snapshots) and the photo slideshow with full screen. It is plain ES5 JavaScript with simple CSS.

- Copy `lite.html` next to `index.html` in `/config/www/dashboard/` and open `/local/dashboard/lite.html`.
- It signs in the same way as the main page and reuses the favourites, photo folder and shared settings already saved.
- Browsers that can't run the main page (iOS 13 and earlier) are sent to the lite page automatically. Add `?full=1` to skip that.
- No Home Assistant app on the device? Open `https://<your HA address>/local/dashboard/lite.html` (or `index.html`) in Safari,
  sign in, then Share → Add to Home Screen. It then opens full screen like an app.

The slideshow's full screen button uses the Fullscreen API where the device has it (prefixed on older iPads) and otherwise
fills the window itself. Inside a Home Assistant webpage card it stretches the card over the whole Home Assistant page.

## Updating and checking your version

The version number shows under the date in the top-left corner (for example `v2026.12.03-7`), and again at the top of Settings. It changes with every update.

To update, copy the new `index.html` over `/config/www/dashboard/index.html`. Open dashboards check for a newer copy a few seconds after loading and every 30 minutes, and reload themselves when they find one. If the version in the corner doesn't change, the browser or kiosk app is keeping an old copy: open the address with `?v=` and anything new on the end, or clear that app's cache.

Settings also shows which voice is in use, how many voices the device has (and how many are British), and the llama.cpp model and last reply time, which helps when the voice or speed isn't what you expect.

## Running it somewhere else

You can also open `index.html` from any web server or a tablet. Put your Home Assistant URL (for example `http://homeassistant.local:8123`) in Settings. For the calendar to load from a different address, allow that address in `configuration.yaml`:

```yaml
http:
  cors_allowed_origins:
    - http://your-dashboard-address
```

Devices, cameras, weather and voice work without this. Only the calendar uses a REST call.

## Voice notes

- Browsers only allow the microphone on **https://** or **localhost**. If you open Home Assistant over plain `http://` on your network, the mic button will tell you so. Typed commands still work. Use your HTTPS address (Nabu Casa, or your own certificate) to enable the mic.
- Speech recognition works in Chrome, Edge and Safari. Firefox doesn't support it, so type commands there.
- Set the voice language in Settings (for example `en-US`, `en-GB`, `hi-IN`).

## AI assistant (llama.cpp)

The command bar can use your own llama.cpp server as its brain. Open **Settings**, check the llama.cpp address (it's preset to `http://192.168.1.79:8080`) and press **Test**. Anything you say or type is then sent to `llama-server` together with a short list of your devices and their states. The model replies with a spoken answer and, when you asked for it, the Home Assistant actions to run, like "set the kitchen lights to 30%", "make the office cool at 22" or "is the front door closed?". It also answers general questions. The conversation shows in a chat panel under the command bar, with a ✓ for each action it ran.

For safety, the assistant can only use a fixed list of actions (lights, switches, fans, AC, covers, media, scenes, scripts, vacuums and so on) on devices that exist. It can lock doors but never unlock them.

In Settings you choose who answers first: llama.cpp (Home Assistant Assist is used if llama.cpp can't be reached), Assist first with llama.cpp when Assist doesn't understand, or Assist only.

What llama.cpp needs:

- Start it so other devices can reach it: `llama-server -m your-model.gguf --host 0.0.0.0 --port 8080`. A model that's good at following instructions works best (for example Qwen, Llama 3.1 or Gemma, 7B or larger). If you add `--api-key`, put the same key in Settings.
- llama-server allows requests from web pages by default, so no CORS setup is needed.
- **https:** browsers block an `https://` page from calling a plain `http://` address. If you open the dashboard over https (for example through Nabu Casa), llama.cpp has to be behind https too, for example through a reverse proxy. Opening the dashboard over `http://` on your home network works as is. Note that the microphone needs https, so on plain http you type commands instead of speaking them.

### Chat with Jarvis

The **Jarvis** tab is a full chat. Type (Enter sends, Shift+Enter adds a line), tap a suggestion, or use the mic. Jarvis answers any question, not just home control: facts, maths, recipes, explanations, ideas or small talk, and it remembers the conversation. In the same chat it can still control the house ("yes, dim the lights"). Replies in the chat can be longer than spoken ones. **🔊 Speak** reads replies aloud, and **New chat** starts over. The conversation is kept in that browser and also shows in the pop-up under the command bar. Saying or typing "show Jarvis" opens the tab.

General questions need an AI brain. Jarvis uses your llama.cpp server when this screen can reach it. Otherwise it asks Home Assistant using the conversation agent of your preferred Assist pipeline, so if that pipeline uses an AI agent (for example a llama.cpp, Ollama or OpenAI conversation integration), general questions work there too, including over https. Home Assistant's built-in agent only controls devices, and the chat says so when that's all it has.

### Ask Jarvis from the photo frame

The slideshow (in both `index.html` and `lite.html`) has a **🎤 Jarvis** button. Tap it and speak; where the browser can't listen (older iPads, or a page opened over http), a text box opens instead, and the iPad keyboard's own dictation key works there. The question and answer show over the photo and the answer is read aloud. It's the same Jarvis as the chat, so it answers general questions and controls the house.

The lite dashboard also has a **Jarvis** tab with the same chat. It uses the same llama.cpp and Home Assistant settings, and the same saved conversation, as the full dashboard.

### Keep listening

Press the mic (in the command bar, the Jarvis tab or the 🎤 Jarvis button on the photo frame) **once** and Jarvis keeps listening: say one thing after another without pressing again. The button turns red and pulses while it's on. Press it again to stop. Jarvis stops listening while he works on a command and while he speaks, so he doesn't hear himself, then listens again. This needs a browser with speech recognition (Chrome, Edge, newer Safari) on an https address. On older iPads the button opens a text box instead, where the keyboard's dictation key works.

### Jarvis voice

In **Settings → Assistant voice**, **Jarvis** (the default) uses the best British male voice the device has, slightly lower and faster, and the llama.cpp assistant talks like J.A.R.V.I.S. and calls you "sir" (switch to **Friendly** under personality). Press **Preview** to hear it, and adjust pitch and speed.

Many tablets and kiosk browsers have no British male voice. For the same Jarvis voice on every screen, install the **Piper** add-on in Home Assistant (with the Wyoming integration). The dashboard then has Home Assistant speak replies with the Piper voice `en_GB-alan-medium` (or `en_GB-northern_english_male-medium`); Jarvis picks this automatically when the device has no British male voice, or you can choose it in the voice list.

### Faster replies

- Simple commands such as "turn off the kitchen lights" or "set the thermostat to 22" run instantly without the AI (turn this off in Settings if you prefer).
- llama.cpp replies stream in: the chat shows the answer as it's written and the first sentence is spoken as soon as it's ready.
- "Thinking" is switched off for models that support it (Qwen 3 and similar), which is usually the biggest delay.
- The instructions and device list are loaded into llama.cpp's cache when the dashboard opens, so the first command doesn't pay for them.
- Each reply shows how long it took. If it's still slow, the model is the limit: a smaller model (3B–8B, Q4) or GPU offload (`-ngl 99`) makes the biggest difference. Starting llama-server with `--parallel 1` keeps the cache for this dashboard.

## Photo frame sources

Open **Photos → ⚙ Sources**.

**NAS (through Home Assistant).** In Home Assistant, go to Settings → System → Storage → **Add network storage**, enter your NAS share, and choose usage **Media**. Then in the dashboard press **Browse…**, open the folder with your photos and press **Use this folder**. All subfolders are included (up to 10 levels deep, up to 5,000 photos), skipping NAS system folders such as `@eaDir` and `#recycle`, and only formats browsers can show (JPEG, PNG, WebP, GIF, AVIF, BMP; not HEIC). The slideshow starts as soon as the first photos are found, while the rest of the NAS is still being scanned; the full list is then kept in the browser and refreshed in the background every 12 hours. If no folder is chosen, `media-source://media_source/local/FNOS/photo` is used. Photos you put in Home Assistant's own `/media` folder work the same way.

**When a photo was taken** shows above the clock (📷). It comes from the camera's own date in the JPEG (date and time). If there is none, a date in the file name is used (day only), then the year/month folder (`2015/2015-10`). Photos with none of these show no date.

**Google Photos.** Google only lets apps show photos that you pick, so you choose photos or albums in Google Photos and the dashboard keeps copies in this browser. It needs a free Google OAuth client ID and an https address for the dashboard (Nabu Casa or your own certificate):

1. Go to the Google Cloud console, create a project, and enable the **Google Photos Picker API**.
2. Set up the OAuth consent screen (External) and add your Google account as a test user.
3. Create credentials → **OAuth client ID** → Web application, and add your dashboard's address (for example `https://xxxx.ui.nabu.casa`) under Authorized JavaScript origins.
4. Paste the client ID into Photos → Sources and press **Pick from Google Photos**. Choose photos in the Google window that opens, then come back.

To add more later, pick again. **Remove all** deletes the saved copies.

**This device.** Upload photos from the computer or tablet you're using. Photo booth shots are kept here too.

The camera for the photo booth, like the microphone, only works on https:// or localhost.

## PIN lock

Open **Settings**, type a 4 to 8 digit PIN and press **Save**. Once a PIN is set:

- The dashboard opens on a lock screen with a keypad (a keyboard works too).
- A lock button appears in the top bar, and Settings asks for the PIN.
- It locks itself after the idle time you pick in Settings (never, 1, 5, 15 or 60 minutes).
- After 5 wrong tries it waits 30 seconds before accepting more.

To change the PIN, type a new one in Settings. To turn it off, press **Remove PIN**. If you forget it, clear this site's data in the browser and set the dashboard up again.

The PIN keeps guests and kids out on a shared wall tablet. It isn't strong security, because the Home Assistant token is stored in the same browser. For real protection, give the dashboard its own Home Assistant user with limited access.

## Good to know

- The token is stored in that browser's local storage. On a shared wall tablet, consider creating a separate Home Assistant user for the dashboard.
- Room filters need an admin user's token. With a non-admin token, the room chips are hidden and the type filters still work.
- Hidden, disabled and diagnostic entities are left out, the same way Home Assistant hides them.
- You can pre-load settings with `index.html?url=http://ha.local:8123&token=YOUR_TOKEN`. The values are saved and removed from the address bar.
