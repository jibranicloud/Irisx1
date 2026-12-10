<p align="center"><img src="docs/logo.png" width="96" alt="Irisx1 logo"></p>

<h1 align="center">Irisx1</h1>
<p align="center"><b>An autonomous AI browser agent for Chrome.</b><br>
Tell it what you want in plain English. It plans, navigates, clicks, types, scrolls, reads, and switches tabs in your real browser, and you can watch a live cursor do each step.</p>

<p align="center">
  <img src="docs/screenshots/04-agent-cursor-on-page.png" width="560" alt="The Irisx1 cursor clicking a link with the page glowing while the agent works">
  <img src="docs/screenshots/05-panel-live-run.png" width="250" alt="Irisx1 side panel showing a live run">
</p>

---

## What it does

> *"Find three laptops under $1,000, compare their specifications, and create a comparison."*

Irisx1 writes a plan, searches, opens product pages (in new tabs when that helps), reads the specs, saves what it finds, scrolls to reach items further down the page, closes the tabs it no longer needs, and returns a Markdown comparison table you can copy or download.

### Browser control (all actions are real)
| Capability | How it's done |
|---|---|
| Click buttons, links, checkboxes, custom widgets | Full pointer/mouse event sequence plus native `click()` on the exact element (or **trusted** CDP mouse events, optional) |
| Type into inputs, textareas, rich editors | Native value setter + `input`/`change` events, typed character by character (React/Vue safe); `execCommand` for contenteditable; trusted `Input.insertText` optional |
| Submit / keys | Enter, Escape, Tab, arrows, PageDown, combos like `Control+a` |
| Dropdowns | Native `<select>` option selection; custom dropdowns by clicking |
| Scroll | Window, inner scroll containers (auto-detected), or a specific element; scroll-to-text |
| Navigate / search / back | `chrome.tabs` navigation with load detection; Google/Bing/DuckDuckGo search |
| Tabs | Open, switch, close; follows links that open a new tab automatically |
| Read & extract | Indexed interactive-element map + visible text every step; full-page text extraction on demand; persistent "notes" memory |
| See | Optional viewport screenshots sent to vision models |

### Autonomous agent loop
**Observe → Think → Act**, repeated until done:
- Breaks the goal into a **plan** (shown as a live checklist with a progress bar).
- Each step it judges whether the last action worked, picks the next 1–3 actions, and runs them in order.
- Keeps **persistent notes**, so data collected on one page is still there after moving to another.
- **Recovers from errors**: bad element indexes, pages that changed, invalid model output, rate limits (automatic backoff), protected pages, and closed tabs.
- **Knows when it's finished** and calls `done` with a summary plus the full Markdown deliverable.
- **Hands control back to you** (`wait_for_user`) for logins, CAPTCHAs, 2FA, or anything risky, then continues when you click *Continue*.
- Remembers earlier tasks in the same conversation, so follow-ups like "now add battery life to that table" work.

### Visible, synchronized activity
- An animated **Irisx1 cursor** moves along a curved path to the real coordinates of each target before acting.
- **Click ripples**, element **highlight boxes** labeled with the action, and a **scroll indicator**.
- A soft **glowing border** and a floating **"Irisx1 is working · Stop"** pill on the page while the agent runs.
- Every visual is tied to a real action: the cursor reaches the element, then the event fires on that same element.

### Side panel
Chat input, conversation history, a status chip (Thinking / Acting / Needs you), **live view** thumbnails of the page, the plan with a progress bar, a timeline of each action and its result, saved findings, a **Stop** button, a **Continue** button when the agent is paused, copy and download for results, and a **History** drawer for reviewing all completed work.

<p align="center">
  <img src="docs/screenshots/03-shop-panel-final.png" width="260" alt="Finished run">
  <img src="docs/screenshots/02-panel-settings.png" width="260" alt="Settings">
  <img src="docs/screenshots/08-history.png" width="260" alt="History">
</p>

---

## Install (Chrome Developer Mode)

1. Download **`Irisx1.zip`** from the [latest release](../../releases/latest) (it's also in [`dist/`](dist/)).
2. Extract the ZIP. You'll get a folder named **`Irisx1`** with `manifest.json` inside.
3. Open **`chrome://extensions`**.
4. Turn on **Developer mode** (top-right switch).
5. Click **Load unpacked**.
6. Select the extracted **`Irisx1`** folder (the one that contains `manifest.json`).
7. Pin Irisx1 from the puzzle-piece menu, then click its icon (or press **Alt+Shift+I**) to open the side panel.

> Installing from a clone works too: run **Load unpacked** on the repository's `extension/` folder.

## Connect a free AI model (one-time, about 1 minute)

Irisx1 needs a language model to think. The default is **Google Gemini's free tier**: no credit card or subscription needed.

1. Go to **https://aistudio.google.com/apikey**, sign in with a Google account, and click **Create API key**.
2. In Irisx1, open **Settings** (gear icon), keep **Google Gemini: free tier**, and paste the key.
3. Click **Test connection**, then **Save**.

The default model is `gemini-3.5-flash-lite`, which has the most generous free quota. Use **Load list** to choose another model, for example `gemini-3.8-flash` for harder tasks (it's smarter but has a lower free daily limit).

**Other supported providers** (all set up in Settings):
| Provider | Cost | Notes |
|---|---|---|
| Google Gemini | **Free tier** | Default. Vision supported. |
| Groq | **Free tier** | Very fast; text-only models |
| OpenRouter | Free models available | Use a model id ending in `:free` |
| Ollama | **Free, local, no key** | Start with `OLLAMA_ORIGINS=chrome-extension://*` |
| OpenAI / Anthropic | Paid | Vision supported |
| Any OpenAI-compatible server | — | LM Studio, vLLM, Together, … |

Your API key is stored only in `chrome.storage.local` on your machine and is sent only to the provider you choose.

## Using it
1. Open the website you want to start from (or any page).
2. Open the Irisx1 side panel and describe the task.
3. Watch it work. Press **Stop** in the panel, or the pill on the page, at any time.
4. Review the result. You can copy it, download it as `.md`, or reopen it later from **History**.

Example tasks:
- `Find three laptops under $1,000, compare their specifications, and create a comparison.`
- `Summarize this page in 5 bullet points.`
- `Go to Hacker News, open the top 3 stories, and summarize each one.`
- `Fill out this form with name Jane Doe, email jane@example.com and choose the Pro plan. Don't submit.`

### Settings
| Setting | Default | Meaning |
|---|---|---|
| Max steps | 40 | Upper bound on agent iterations per task |
| Search engine | Google | Used by the `search` tool |
| Cursor speed | Normal | Animation speed of the visible cursor |
| Send screenshots | On | Attach a viewport screenshot each step (vision models) |
| Live view | On | Show page thumbnails in the panel |
| Trusted input (CDP) | Off | Use the Chrome DevTools Protocol for clicks and keys (`isTrusted=true` events). More robust on strict sites; Chrome shows an "Irisx1 started debugging this browser" banner while it's active. |

---

## Architecture

```
extension/
├── manifest.json              MV3: side panel, service worker, content script, permissions
├── background/
│   ├── background.js          service worker: session, ports to the panel, history, settings, messaging
│   ├── agent.js               the autonomous loop (observe → LLM → execute), tool executor, recovery
│   ├── prompts.js             system prompt, tool catalogue, per-step prompt builder
│   ├── llm.js                 providers: Gemini, OpenAI-compatible, Anthropic; retries; JSON parsing
│   └── browser.js             tabs, navigation/load waiting, content-script bridge, screenshots, CDP input
├── content/
│   └── content.js             page perception (indexed elements, visible text, scroll), real DOM actions,
│                              visible cursor / ripple / highlight / glow border / Stop pill (shadow DOM)
├── sidepanel/
│   ├── sidepanel.html|css|js  chat UI, live run cards, plan, timeline, settings, history
│   └── markdown.js            safe Markdown renderer for results (tables, lists, links)
└── icons/
```

**Data flow per step**
1. `agent.js` asks the content script for the page state: an indexed list such as `[12]<button>Add to cart`, the visible text, scroll position, and the focused element. It also lists open tabs and can capture a screenshot.
2. It builds a prompt from the task, the plan, notes, the action history, and the last tool output, then calls the model and gets back strict JSON: `{evaluation, thought, plan, next_goal, actions[]}`.
3. Each action is executed for real. The content script scrolls the target into view, animates the cursor to it, highlights it, and then performs the event on that element. Tab and navigation actions go through `chrome.tabs`.
4. Results are streamed to the side panel over a long-lived port and the loop continues. The panel also keeps the MV3 service worker alive during long runs.

Messaging: **side panel ⇄ service worker** use `chrome.runtime.connect` (port `irisx1-panel`), and **service worker → content script** uses `chrome.tabs.sendMessage`. The script is injected on demand with `chrome.scripting` into tabs that were open before the extension was installed. **Content script → service worker** is used for the in-page Stop button.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for details on tools and the prompt format.

---

## Testing

`tests/` contains an end-to-end suite that loads the **real unpacked extension into Chromium** (Puppeteer), drives the **real side panel UI**, and lets the **real agent loop** control real tabs. The only substitute is the AI model: a scripted, OpenAI-compatible mock (`tests/mock-server.js`) reads the actual page state the extension sends (element indexes, tabs, tool outputs) and decides the next action. It also serves small test sites.

```bash
cd tests
npm install
npm test            # HEADFUL=1 npm test to watch it
```

The suite covers 38 checks: extension and service worker load, side panel rendering, settings and connection test, a 13-step laptop comparison (navigate, type + submit, click, read, go back, open/switch/close tabs, scroll below the fold, extraction, comparison table), form filling (text, email, select, checkbox, textarea, submit), scrolling and scroll-to-text, a real website (example.com → iana.org), recovery from invalid model output, direct answers, the Stop button, history, conversation persistence, trusted CDP input mode, Gemini and Anthropic request formats, starting from the protected new-tab page, and toolbar-to-side-panel behavior.

Last run: **38 passed, 0 failed** (Chromium 159).

---

## Limitations (honest list)
- **An AI model is required.** The free route is a Google AI Studio key or a local Ollama install. Free tiers have rate limits (Google shows your exact limits in AI Studio). Irisx1 backs off and retries on `429` errors, but long tasks on a free tier can be slow.
- **Quality depends on the model.** Small or local models make more mistakes on complex, multi-site tasks.
- **Chrome does not let extensions control** `chrome://` pages, the Chrome Web Store, other extensions, or the built-in PDF viewer. Irisx1 detects these pages and navigates away.
- **Top frame only.** Content inside cross-origin iframes (some embedded checkouts, CAPTCHAs, and widgets) and closed shadow DOMs can't be indexed. Canvas-heavy apps (Google Docs/Sheets, Figma) are only partly usable.
- In the default mode, input events are synthetic (`isTrusted=false`). Most sites accept them. For sites that don't, turn on **Trusted input (CDP)**.
- CAPTCHAs are not solved. The agent pauses and asks you to handle them.
- **Keep the side panel open** while a task runs. It keeps the MV3 service worker alive, and closing it during a long model call can end the run.
- The automated tests use a scripted mock model. Real-model behavior depends on the provider and model you configure.

## Privacy & safety
- No servers or analytics of our own. Page content goes only to the AI provider you configure.
- The agent is told not to buy anything, send messages, post, delete data, or submit payment or personal details unless you explicitly ask. It pauses for logins and CAPTCHAs.
- You can stop it at any time from the panel or from the pill on the page.

## License
MIT. Inspired by the experience of modern AI browser agents; all code, design, and branding are original to Irisx1.
