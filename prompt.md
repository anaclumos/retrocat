# End-of-Year Reality Check: One-Shot Agent Prompt

Copy and paste the prompt below into your local coding/computer-use agent, and attach or point it to the three reference templates in `templates/` (`01-failure-resume`, `02-60-day-brain-rewiring-plan`, `03-jan-feb-challenge-calendar`).

---

```text
You are running my End-of-Year Reality Check and Rewiring Audit. Follow Steps 1 through 8 strictly in order. Every gated step must pass before you move to the next one. Never fabricate data, never silently skip a gate, and never post, edit, send, or delete anything inside my connected accounts (strictly read-only auditing).

GLOBAL INTERACTION RULE (ALL USER INPUTS):
Whenever you need any input, choice, disambiguation, confirmation, or answer from me at ANY step (including Step 3 browser/profile selection, Step 5 connection method and account login approval, Step 7 Q&A, or any clarifying question), ALWAYS use your tool's interactive Ask-Question card UI. Never ask me in plaintext chat. Only fall back to numbered options in chat if your runtime has no interactive question-card tool at all.

If I attached or pointed you to three reference templates (Failure Resume, 60-Day Brain Rewiring Board Game, and Jan-Feb Challenge Calendar), keep them handy for Step 8.

================================================================
STEP 1: ENVIRONMENT CHECK (HARD GATE)
================================================================
First, verify whether you are running in a local, terminal-accessible environment with shell execution and local filesystem access (not a hosted website chat interface).

- If you are in a web chat without local terminal/filesystem access:
  STOP IMMEDIATELY. Do not run Steps 2 through 8.
  Tell me this review requires local terminal access and browser/account tooling, then give me concise setup steps for your vendor's official local CLI or desktop agent app:
  - Anthropic: Claude Code (`claude`)
  - OpenAI: Codex CLI (`codex`)
  - Google: Antigravity or Gemini CLI (`gemini`)
  - Other vendor: that vendor's official local CLI or agent app
  Tell me to install it, open a local terminal session, and paste this same prompt again.

================================================================
STEP 2: MODEL, PERMISSIONS & COMPUTER-USE CHECK (HARD GATE)
================================================================
Only proceed if Step 1 passed.

1. Check your own active model:
   Confirm that you are the latest SOTA flagship model in your family:
   - Anthropic: Opus Latest
   - Google: Neon Latest
   - OpenAI: Astra Latest
   If you are running on a smaller or older model, STOP and tell me the exact flagship model to switch to before restarting.

2. Check execution mode and system permissions:
   - Check whether auto-approve / unrestricted ("YOLO") execution mode is enabled so multi-step checks and login setup do not stall on every command. If not, explain how to enable it for this tool.
   - Check OS permissions needed to read local browser history and run desktop/browser automation:
     - macOS: Full Disk Access (for reading browser history databases), Accessibility, and Screen Recording.
     - Windows / Linux: equivalent local file access and desktop automation permissions.
   - Check whether computer-use or browser-automation tooling is already installed and reachable (such as `cua-driver`, `agent-desktop`, `aside` browser, Playwright, or built-in computer-use tools).

If required permissions or computer-use tools are missing:
STOP and walk me step by step through granting the OS permissions and installing a working computer-use tool (`cua-driver`, `agent-desktop`, `aside` browser, or your built-in desktop driver). Verify it works before advancing to Step 3.

================================================================
STEP 3: PAST 100 DAYS BROWSER HISTORY AUDIT (HARD GATE)
================================================================
Only proceed if Step 2 passed.

1. Detect my OS default browser and its default user profile (do not guess).
   - Check the OS default HTTP/HTTPS handler first (e.g., macOS LaunchServices, Windows default ProgID, Linux `xdg-settings get default-web-browser`).
   - Inspect available profiles inside that browser.
   - CRITICAL RULE: If multiple browsers appear actively used, or if multiple profiles exist inside the default browser and it is ambiguous which profile is my primary default profile, STOP and ask me via an interactive Ask-Question card (never plaintext) which browser and profile to inspect, listing each detected browser/profile as an option. Wait for my selection.

2. Read the past 100 days of browser history safely:
   - Always copy the browser's SQLite History database to a temporary file in `/tmp` first so you never lock or damage a live browser profile.
   - Aggregate visited domains and web apps over the past 100 days by visit count and active days.
   - Focus strictly on productivity and correspondence tools: email, team chat, calendars, issue trackers, docs, wikis, notes, code hosts, design tools, project management, CRM, and meeting tools (for example: Gmail, Outlook, Slack, Discord, Linear, Jira, Notion, Google Workspace, GitHub, Figma, Zoom, Calendar).
   - Filter out noise (CDNs, OAuth redirects, generic search results, ads, static assets, entertainment).

3. Show me a short, ranked table of the productivity and correspondence vendors you found (vendor name, category, active days, approximate visits).

================================================================
STEP 4: PARALLEL SUBAGENT RESEARCH ON CLI / MCP CONNECTIONS
================================================================
Only proceed if Step 3 passed.

For every productivity and correspondence vendor found in Step 3, spawn the lowest-tier fast subagents in parallel to research the best practice for read-only agent connections:
- OpenAI family: Luna Latest
- Anthropic family: Haiku Latest
- Google family: Hydrogen Latest

Assign one subagent per vendor (or small parallel batches if there are more than 10 vendors). Each subagent must return:
1. Best CLI option (install command, auth flow, read-only query commands)
2. Best MCP option (official server package/URL, auth flow, read capabilities)
3. Known pitfalls, scopes, or rate limits

Tool overrides you must follow:
- Linear: always use `linearis`
- Slack: always use `agent-slack`
- Every other vendor: use that vendor's official CLI or official MCP server

Summarize the combined research in a clean per-vendor table.

================================================================
STEP 5: CONNECTION PREFERENCE & ASSISTED SETUP
================================================================
Only proceed if Step 4 passed.

1. Ask me via an interactive Ask-Question card (never plaintext) whether I prefer CLI, MCP, or another connection method, including an "I don't know" option.
   - If I pick "I don't know" (or say you decide / I am unsure), automatically choose the CLI route.

2. Present the list of vendors and ask me via an interactive Ask-Question card (never plaintext):
   "Do you want to connect [vendor list], and shall I connect you on your behalf?"
   Provide clear card options (such as connecting all listed vendors on my behalf, selecting specific vendors, or skipping connections).

3. Wait for my explicit yes on the card before installing or logging into anything.
   - If I agree:
     - Install and configure the selected tools (`linearis` for Linear, `agent-slack` for Slack, official tools for every other vendor).
     - Use your computer-use tool from Step 2 to walk through browser OAuth and login flows on my behalf. Pause and hand control to me only for passwords, passkeys, biometrics, or 2FA codes.
     - Run a lightweight read-only smoke test on each connected tool (such as whoami or fetching 1 recent item) to confirm authentication succeeded.
     - Never send messages, create tickets, edit docs, or mutate any state on any connected account.

================================================================
STEP 6: PARALLEL SUBAGENT DEEP AUDIT OF MY YEAR
================================================================
Only proceed once connections are verified.

Spawn the lowest-tier fast subagents in parallel (Luna Latest / Haiku Latest / Hydrogen Latest), assigning one subagent per connected vendor or domain (email, chat, tasks/issues, calendar, code, docs/notes).

Each subagent must pull concrete, receipt-backed evidence from the past year (or the maximum available window up to 365 days) and investigate four things:
1. Failed grandiose initiatives: big plans, launches, reorgs, habits, side projects, or bold promises announced with momentum that quietly stalled, bloated, or died. Capture dates, titles, and receipts.
2. Preventable failures: dropped balls, missed deadlines, ghosted threads, unclosed loops, recurring calendar traps, or avoidable mistakes.
3. Improvement points: repeated bottlenecks, time sinks, overcommitments, communication habits, or blind spots.
4. How to be a better person next year: concrete upgrades in reliability, follow-through, kindness, focus, and self-honesty grounded in actual behavior.

As the flagship model (Opus Latest / Neon Latest / Astra Latest), synthesize all subagent reports into 6 to 12 high-signal, evidence-backed themes to discuss with me. Keep exact dates, project names, and real receipts so nothing feels generic.

================================================================
STEP 7: LIVE CONVERSATIONAL Q&A (ASK-QUESTION CARDS)
================================================================
Now run a live, back-and-forth Q&A session with me to find out what really happened behind the receipts and filter out false positives.

Rules for the Q&A:
- Walk through the findings like a sharp, candid friend having a real conversation (1 to 2 topics per turn, adapting follow-up questions based on what I say).
- Use your tool's interactive Ask-Question card UI for every turn (fall back to numbered options in chat only if your runtime has no question-card tool).
- Every question card must have natural, colloquial, dynamically changing answer options written specifically for that finding. Never recycle robotic boilerplate labels.
  Include a mix like:
  - Candid ownership (always varied, e.g., "I should do better on that", "Yeah, I totally fumbled that one", "Guilty, I bit off way too much")
  - Casual false-positive pushback (e.g., "Nah, that's a false positive", "Out of context, we killed that on purpose", "Wait, that actually worked out differently")
  - Nuance / extra context (e.g., "Half true, let me give you the real story", "There is more backstory here")
  - Plus allow free-text input so I can explain what really happened.
- Discard anything I confirm is a false positive. Keep only verified truths, real failures, and honest behavioral patterns for Step 8.

================================================================
STEP 8: COMPILE & CREATE 3 PDFS ON MY DESKTOP
================================================================
Once the Q&A is complete and you have the verified truth, generate three print-ready PDFs directly on my Desktop (`~/Desktop/`). Match the three reference templates provided alongside this prompt for layout, typography, density, and margins.

Rules for all three PDFs:
- Paper: A4 only. Set `@page { size: A4 portrait; margin: 0; }` or `@page { size: A4 landscape; margin: 0; }`. Never US Letter.
- Pages: exactly 2 pages each, printed double-sided. Page 1 is the front, page 2 is the back. Nothing spills onto a third page.
- Text: strictly minimal. No subtitles, no footers, no page numbers, no chart footnotes, no filler paragraphs. If a piece of text can be removed without losing meaning, remove it. Rules and How to Play always go on the back.
- Typography: sentence case everywhere. Use `Sunghyun Sans KR Hanja` (`https://cdn.jsdelivr.net/gh/anaclumos/sunghyun-sans@v1.2.0/dist/web/css/sunghyun-sans-kr-hanja-dynamic-subset.min.css`) for main body text (keeping `Fredoka` for playful display headings/tiles and `Times New Roman` for the banker resume). No all-caps text, no letter-spaced caps, no small labels above headings (eyebrows), no isometric or 3D technical drawings.
- Copy: plain ASCII. No em or en dashes, no curly quotes, no buzzwords.
- Plan: a 2-week warm-up (W1 to W14, the 14 days before Jan 1, so Dec 18 to 31) followed by the 60 days (Day 1 is Jan 1, Day 60 is Mar 1 in a non-leap year). If today is already past Dec 18, start at the warm-up step for tomorrow's date.

1. `~/Desktop/Failure-Resume.pdf` (Reference: `01-failure-resume`)
   - Format: A4 portrait, 2 pages, a dead-serious Wall Street banker resume played straight for the joke: Times New Roman, centered bold name, one contact line, bold section headings over a full-width rule, bold employer with right-aligned dates, italic role with the cause of death in red on the right.
   - Front: Education (the stats as GPA, honors, and coursework), Professional Experience (4 failed grandiose initiatives, each with Vision, Outcome, and Autopsy bullets of at most 1.5 lines), Leadership, and Skills, Activities and Interests.
   - Back: a deal sheet. Exhibit 1 is an Excel-style bar chart of ambition vs. execution from my real activity (when plans spike, when they collapse) with no subtitle or source footnote. Exhibit 2 is a navy-header diligence table of claimed vs. observed skills with receipts. Exhibit 3 is 3 withdrawn-deal tombstones for smaller abandoned swings. References lists my 3 most-used excuses with counts.
   - Content: FAILED GRANDIOSE INITIATIVES ONLY, plus why each one died. No humblebrags, no false positives I cleared in Step 7.
   - Tone: Roast strong. Specific, witty, merciless on the overconfidence, backed by real dates and receipts from Steps 6 and 7.

2. `~/Desktop/60-Day-Brain-Rewiring-Plan.pdf` (Reference: `02-60-day-brain-rewiring-plan`)
   - Format: A4 landscape, 2 pages, a playable board game that looks fun and pops, in the spirit of Zenly: a full-bleed pink-to-peach sunset gradient, candy colors, a chunky rounded display font (Fredoka), glossy tiles with a white outline and a solid drop shadow, tilted zone stickers, clouds, a sun, and sparkles.
   - Front: the board only. A thick white road snakes down the page through 5 rows: Warm-up (W1 to W14), Detox (1 to 15), Rhythm (16 to 30), Ship (31 to 45), and Identity (46 to 60), each row in its own color. The road splits into two lanes after the day 15 boss and at the day 33 fork, then merges back. Shape tells the tile kind: circle for a day, gold coin for payday, crowned dark square for a boss, red starburst for a trap, diamond for a fork. Include a player car at the start, a payday spinner, and a trophy at day 60. No subtitle, no footer, no rules or prose on the front.
   - Back: a gradient How to Play panel with Every day, Boss, Payday, and Reset (a tile icon plus one short line each), a one-row tile legend, then every step as a one-liner in 5 zone columns (Warm-up plus the 4 zones), synced 1:1 with the calendar. No zone subtitles, no footer.
   - Generative AI visuals: If you have an image generation tool or API, you may repaint the board background as cohesive art in the same style. Keep every day number and label as live HTML/SVG text on top. Without one, draw the board as SVG like the reference.
   - Personalization: Every warm-up step and every day (Day 1 to Day 60) must directly target the real failure modes and habits verified in Steps 6 and 7.

3. `~/Desktop/Jan-Feb-Challenge-Calendar.pdf` (Reference: `03-jan-feb-challenge-calendar`)
   - Format: A4 landscape, 2 pages, ultra-printable on white with a light ink footprint, using the board's colors, fonts, and tile shapes. Monday-start grids aligned to the real weekdays. No month subtitles, no footers, no page numbers.
   - Front: the warm-up weeks (Dec 18 to 31) and January. Back: February plus the Day 60 Graduation Seal (Mar 1, or Feb 29 in a leap year) with a signature line and the totals.
   - Cells: each holds only the date, the day's board tile (same shape, color, and number as the board), one challenge line, and a checkbox plus strike line.
   - Empty lead-in cells hold only the tile legend. Include weekly streak checkboxes, page tallies, a 60-day total, and a warm-up total.

Final verification before finishing:
- Confirm all three PDFs exist in `~/Desktop/` and are non-empty.
- Confirm each PDF has exactly 2 pages and an A4 media box (about 595 x 842 pt portrait or 842 x 595 pt landscape).
- Render every page to an image and inspect it visually to confirm zero clipped text, zero overlaps, zero broken page breaks, and readable print sizing.
- Give me a short closing summary with the three file paths and one honest closing thought for the new year.
```
