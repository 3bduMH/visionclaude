# VisionClaude on Meta Ray-Ban Display — Plan

**Goal:** Run our own AI tools on Meta Ray-Ban Display (MRBD) glasses: check tasks and messages, and get work done from the lens, backed by the VisionClaude channel and Claude Code.

## Meta's two SDKs

| | `meta/meta-wearables-webapp` | `meta/meta-wearables-dat-ios` (v1.2.0) |
|---|---|---|
| What it is | Agent skills plus docs for **Web Apps**: HTML/JS pages that render on the glasses display | Native Swift SDK (**Device Access Toolkit**): camera/audio streaming, **Display**, inputs, speech, "Hey Meta" invocations |
| Runs where | Hosted on a public HTTPS URL and loaded by the glasses | Inside our iPhone app, talking to the glasses over BLE/Wi-Fi |
| Glasses | Display models only | Ray-Ban Meta (camera) **and** Display models |
| Effort | Low: React + Vite + UI Toolkit, deploy, paste URL | Higher: Xcode, Meta app registration, `MWDATDisplay` |
| Fit for VisionClaude | Fastest route to a glanceable dashboard | The existing iOS app already uses DAT (camera). Adding `MWDATDisplay` gives us camera, voice and the lens in one app |

**Recommendation:** Path A (Web App) first, to get something on the lens quickly. Then Path B: upgrade the iOS app's DAT and push Claude's replies to the display.

Both SDKs share a docs MCP server, `https://mcp.developer.meta.com/wearables` (no auth), with the tools `search_webapps_docs` and `search_dat_docs`.

---

## Task list

- [ ] **1. Hardware**
  Meta Ray-Ban **Display** glasses with the **Neural Band** (EMG wristband: it drives D-pad focus and pinch-to-select). Pair them in the Meta AI app and update the glasses software. Camera and mic in web apps need **glasses software v131+**.

- [ ] **2. Developer access**
  - Create an account at the Wearables Developer Center (wearables.developer.meta.com).
  - Turn on Developer Mode in the Meta AI app: **Settings → App Info → tap the App version number 5 times → Enable**.
  - Camera and mic in a web app need **verified** Developer Mode, which means completing identity or business verification in the Developer Center.
  - The DAT (iOS) path also needs an app registered in the Developer Center (`MetaAppID`, `ClientToken`, `TeamID`).

- [ ] **3. Coding agent and Meta's toolkit** (steps 3 and 4 of the original list, merged)
  In Claude Code:
  ```
  /plugin marketplace add https://github.com/meta/meta-wearables-webapp
  /plugin install meta-wearables-webapp@meta-wearables
  claude plugin marketplace add meta/meta-wearables-dat-ios      # for Path B
  claude plugin install mwdat-ios@mwdat-ios-marketplace
  ```
  This adds the skills (`ai-glasses-webapp-build`, `-ui`, `-device`, `-webmcp`, `-test`, `-optimize-performance`, `-publish`) and the docs MCP server. Restart the session after installing so the plugins load.

- [ ] **4. Pick the first tool**
  Use something VisionClaude can already feed. Suggestion: **"Now" dashboard**, showing the last Claude reply, pending tasks and unread messages, with one Select action ("ask Claude").

- [ ] **5. Build the web app**
  React + Vite + TypeScript on the **UI Toolkit for MRBD** (`@wearables-ui-toolkit/mrbd`). Hard constraints:
  - 600×600 responsive viewport; don't hardcode the size.
  - D-pad (arrow keys) to move focus, pinch (Enter) to select. There is no touch and no cursor.
  - **Black is transparent** on the additive display. Use the Toolkit's window background.
  - Under **300 KB first load and fewer than 15 requests**. The link is slow (about 16 ms per KB).
  - 30 Hz panel, so no 60 fps animation loops.

- [ ] **6. Test before using the glasses**
  - Run the `ai-glasses-webapp-test` quality gate: typecheck, build, 600×600 headless checks, focus, a11y and performance budget.
  - Use the **Meta Ray-Ban Display Simulator** Chrome extension for additive blending, the D-pad and a QA checklist.
  - Run `ai-glasses-webapp-optimize-performance` before release.

- [ ] **7. Host it on public HTTPS**
  Any host works. Meta's publish skill targets Vercel, and Cloudflare Pages is fine too. Camera and mic must be requested from the app's top-level page on its own HTTPS origin, not inside a cross-origin iframe.

- [ ] **8. Add it to the glasses**
  - Option A: scan the `qr-publish.png` written by the publish skill. It deep-links into Meta AI.
  - Option B: in Meta AI, go to **Devices → Display Glasses settings → App connections → Web apps → Add a web app**, then enter a name and the URL.

- [ ] **9. Test and iterate on the glasses**
  Check readability outdoors and indoors, focus order, wristband gestures and load time. Fix, redeploy and reload.

- [ ] **10. Connect it to the real agent and data**
  - **Backend:** the channel server (`channel/server.ts`, port 18790, Bearer token) runs on the Mac and only on the LAN. The glasses need a public HTTPS or WSS endpoint, so expose it through a **Cloudflare Tunnel** (or similar). Keep token auth on, and add CORS for the web app's origin.
  - **Never ship the channel token inside the public web app bundle.** Pair the app instead, for example with a short-lived code entered once and stored in `localStorage`.
  - **Voice:** add **WebMCP** tools (`ai-glasses-webapp-webmcp`), so "Hey Meta, ask Claude what's next" calls the app's registered tools on `document.modelContext`.

- [ ] **11. (Path B) Upgrade the native iOS app**
  - `ios/project.yml` points at the old `github.com/facebook/meta-wearables-dat-ios` from `0.5.0`. Move it to `https://github.com/meta/meta-wearables-dat-ios` at `1.2.0`. Expect API changes: read `CHANGELOG.md`.
  - Requirements: Xcode 26.4+, Swift 6.3+, iOS 17.2+.
  - Add `MWDATDisplay`, choose a device with `AutoDeviceSelector(filter: { $0.supportsDisplay() })`, then `session.addDisplay()` to show Claude's replies on the lens.
  - Optional: DAT **Speech** and **Voice Invocations** ("Hey Meta, open VisionClaude"), plus **Wi-Fi Aware** streaming on iOS 26.5+.
  - Test without hardware using MockDeviceKit and the MockDevice MCP from the `mwdat-ios` plugin.
