# Handoff: Subslavemangr – Daily Hypnosis (repo `lockdown-protocol`)

Claude Code reads this file automatically when it starts in this folder.
Owner: André (writes in German; answer in German, keep it short).

## Environment
- Windows PC, **Claude Code in the Claude desktop app** (not Git Bash).
- Local project folder: `C:\Users\Holy New\repos\hypnotool` (note the space in "Holy New" – always quote paths).
- The folder name (`hypnotool`) may differ from the GitHub repo name (`lockdown-protocol`). Check with `git remote -v` before pushing anything.
- Commit/push only when André asks for it.

## Working rules (from the owner)
- When André must run something himself, give exact copy-paste commands, **one command at a time**.
- Make no assumptions about technical steps or file paths. Ask if unsure.
- Change **only `index.html`** (plus `img/` for pictures). No build step, no frameworks, no extra JS/CSS files.
- **Keep the layout.** Do not redesign. Only add or change what is asked.
- Make a backup copy before larger edits; run a syntax check afterwards.

## What the site is
A single static page, hosted on GitHub Pages:
https://intelligentresponder-max.github.io/lockdown-protocol/
(`?day=N` in the URL simulates day N for testing.)

14 daily hypnosis modules, one opens per day: **Day 1 = 12 Dec 2026, Day 14 = 25 Dec 2026 (Tribute)**.
Later days are locked until their date (`START` and `isOpen()` in the script).
Texts are English; about 15–20 % of key words also appear in Greek in brackets after the English word.

## Files
- `index.html` – everything: HTML, CSS, JS and all texts.
- `img/dial-day1-a.webp`, `img/dial-day1-b.png` – photos for the Day 1 story.
- `index-preview-all-days.html` – preview only (all days unlocked, images inlined). **Do not upload** as the live page.

## Page order (top → bottom)
1. Sticky client navigation: Prev · day dropdown · Next · links (1 Warm-up, 2 Session, 3 Wake-up, 4 Feedback)
2. Hero (title, short intro, Tribute readiness)
3. Warm-up suggestibility tests (3 guided tests with timer + "Did you feel it?")
4. Day picture, day header, reading toolbar (Text size · Breath guide · Countdown 10→1 · Timer; rest under "More settings")
5. Script: I Induction · II Session script · III Session story (with an interactive scene)
6. Emergence (5 wake-up steps)
7. Feedback form → "Create message" → "Copy message" (client pastes it into Discord)
8. Day navigation + "Mark day complete"
9. Protocol schedule (all 14 days)
10. Daily Hypnosis Trajectory (progress, metrics, Christmas countdown)
11. Footer (export log, reset)
Fixed red button **STOP · STOPNOW** (also Esc twice) stops every timer, scene and test.

## Where to edit texts (top of the `<script>`, section "sessions.js")
- `var SAFEWORD='STOPNOW';`
- `var D=[ ["English title","Greek title","induction","session script"], … ]` – 14 entries.
- `var AUTO={…}` – English word → Greek word, added automatically in brackets.
- `var PHOTOS=[]` – optional photo per day, e.g. `PHOTOS[0]='img/day1.jpg'`.
- `STORIES[n]={scene:'…', images:[…], text:"…"}` – session story for day n.
- `START = new Date(2026, 11, 12)` – Day 1 (month is 0-based: 11 = December).
- `EM_STEPS` – the 5 wake-up lines. `TESTS` – the warm-up tests.

### Text markup
- `||` new paragraph · `[3]` pause cue · `{English|Greek}` → "English (Greek)"
- `**BACKFALL**` highlighted word · `%SAFEWORD%` replaced by the safeword

## Story scenes (`storyScene(stage)` dispatcher)
| Day | Title | scene | Feature |
|---|---|---|---|
| 1 | Arrival | dial | dial 10→3 + 2 photos |
| 2 | The Empty Head | window | leaves drifting past a window |
| 3 | Heavy Body | weight | sandbags set down |
| 4 | Listening | waves | Beta → Alpha → Theta waves |
| 5 | Counting Down | sock | 90-second sock-anchor protocol |
| 6 | Calm Obedience | release | stepping stones: jaw, shoulders, hands |
| 7 | Softness of Will | stone | 5 panels (street hypnosis) + stone in open hand |
| 8 | Trust | rail | stairs with handrail, deeper / back up |
| 9 | Stillness | lake | sunny lake, step into the water |
| 10 | Devotion | candle | candle gaze timer 15 s + 30 s, SLEEP, count-up |
| 11 | The Voice | voice | sound wave, slider Voice near ↔ far |
| 12 | The Anchor Word | anchor | harbour ship, Drop / Lift Anchor |
| 13 | Surrender | crane | crane sets 4 containers on the quay |
| 14 | Tribute | lights | 14 harbour lights, "Merry Christmas" |

Pattern for a new scene: a `xxxScene()` function returning HTML, a branch in `storyScene`, click handlers in the delegated `#script-well` listener, and a reset/stop call in `triggerSafeword()` (and in `selectDay()` if it uses timers).

## Content rules – do not change
- **BACKFALL** works only in agreed sessions with André — never at work, while driving or in daily life. This is stated in every module.
- **STOPNOW** always ends everything at once. Every session ends with a proper wake-up (count-up / emergence).
- Keep consent framing ("you may", "as far as it feels right"). The client's will, choices and ability to stop always stay with him.
- Do **not** add: amnesia / "forget the session" commands, neutralising or overriding the client's other choices, routing resistance back, arousal conditioning, or "mindless tool" language.
- Consent check and the checkpoint/"verification" panel were removed on purpose – do not bring them back.

## Checking a change
Syntax check (Node.js must be installed):
```
node -e "const h=require('fs').readFileSync('index.html','utf8');[...h.matchAll(/<script>([\s\S]*?)<\/script>/g)].forEach(x=>new Function(x[1]));console.log('syntax ok')"
```
Then open `index.html` in the browser with `?day=N` and test that day's scene, the safeword button and the feedback copy.

## Publishing
Either André pushes from Claude Code (only when he asks: `git add`, `git commit`, `git push`), or
on github.com → repo `lockdown-protocol` → Add file → Upload files → `index.html` (+ `img/` folder) → Commit.
Settings → Pages: Deploy from branch `main`, folder `/ (root)`.

## Open / ideas
- Greek share is ~14–18 %; can be raised by adding words to `AUTO`.
- Optional: own photos per day via `PHOTOS` + `img/`.
- Two reference PDFs (hypnosis toolkit, Sock Anchor cheatsheet) were analysed earlier; Module 4 of the toolkit was deliberately not used.
