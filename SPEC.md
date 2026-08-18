# Console — rebuild spec

Goal: company agent OS, as close as possible to Grok Bot’s real information architecture and interaction patterns. Do not copy trademarks, logos, or proprietary visual assets.

Visual fidelity comes from founder screenshots in `screenshots/`. The IA below is the verified map. Do not invent menus, tabs, or click-paths.

## Stack (assumed)

Web app. Simple. Ship a working shell first: sidebar + chat + settings + computer pane.

## IA (verified)

### Chrome
- Left sidebar of agents. Current agent’s chat is the main surface.
- Account button at the bottom-left of the sidebar (avatar + account name). Opens settings. Also Cmd+, and command palette “Open settings”. No gear icon in the chrome, no macOS Preferences item.
- Click the agent name in the chat header (or Cmd+Shift+I) to open that agent’s info pane. Close with the X in the pane header. Gear beside the X opens per-agent settings (avatar, name, title, description, per-assistant notifications).
- Info pane: live preview of that agent’s computer (click to full screen) over Routines, plus Channels when a channel connector exists, plus Members in group chats.

### Deleting an agent
- Sidebar, right-click the agent row → Delete. Permanent, removes agent and transcript, with a confirm. Not in Settings. No archive or hide.

### Settings (five tabs only)
1. General — account card: Sign In with Cursor / Sign Out
2. Plugins — marketplace. Full-width “Search plugins”, category chips (All, Featured, Team plugins, plus one chip per category), “View all” on section headers. Plugin detail: Add or Uninstall, Accounts card with per-connector Authenticate. Installed-plugins button (stacked icons + “N installed”) opens “Your plugins”: Installed (live connector status, one-click Authenticate) and Private skills (per-agent enable toggle; open to edit name/description/instructions or delete). “Back to Marketplace” returns.
3. Team Setup — scripts installed on every computer assigned to the current team
4. Appearance — Theme: System / Light / Dark
5. Updates — “Update Grok Bot’s Computer” (button “Update”: fresh instance, keeps files and logins, reinstall software). Two-click confirm (“Click Again to Confirm”). “Reset Grok Bot’s Computer” (button “Reset”) is last-resort snapshot restore. Also “Update Track” (Stable / Nightly) and “Check for Updates” for the app itself (distinct from updating the computer).

### Computer
- Each agent has its own desktop/computer, previewed from the info pane, full screen on click.
- User can take over for login / 2FA / captcha / payment, then hand back.

### Chat (observed, not a full map)
- User and agent messages in a single thread.
- Question widgets: one prompt, selectable options, optional custom input.
- File attachments and images in the thread.
- Connector auth and plugin cards in-place.
- Cloud agent referenced as a card.

## Out of scope
Pixel-perfect clone of proprietary styling. Exact Grok Bot / Cursor branding. Anything not in this spec or in `screenshots/`.
