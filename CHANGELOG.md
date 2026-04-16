# Changelog

All notable changes to ChainNotes will be documented in this file.

## v0.2.0 — 2026-04-16

Major web UX overhaul bringing ChainNotes to parity with the desktop app, plus a 28-test automated regression suite.

### New — Discoverability & Navigation

- **Command palette** (⌘K) — unified launcher for notes and actions. Fuzzy filter by title or tag.
- **Cheat sheet** (⌘/) — overlay listing every keyboard shortcut, grouped.
- **Quick capture** (⌘⇧N) — modal for dumping a thought without leaving your current note. ⌘⏎ saves.
- **Tab bar** — multi-note editing. Drag to reorder, ⌘W close, ⌘⇧T reopen, ⌘1–9 jump, middle-click close. Persisted across reload.
- **Status bar** — bottom strip showing lock state, sync age (click to force sync), on-chain proof, word count.
- **Breadcrumbs** above the title show the folder chain.
- **Sidebar Folders / Tags toggle** — flip between folder tree and a tag-grouped view.

### New — Editor

- **Find in note** (⌘F) — overlay with yellow highlights for all matches and orange for the active one. Enter cycles forward, Shift+Enter back.
- **Wikilink autocomplete** — type `[[` and pick from a fuzzy dropdown of note titles.
- **Wikilink hover preview** — hover any rendered `[[link]]` for a 280ms popover with the target's title, tags, and first 400 chars. Click to jump.
- **Backlinks panel** — every note that links to the current one, plus every outgoing link.
- **Focus mode** (⌘.) — collapse all chrome. Esc or Mode ▾ → Default to restore.
- **Typewriter mode** (⌥⌘T) — caret stays vertically centered as you scroll.
- **Mode ▾ dropdown** in toolbar — visible switcher so focus mode is never a one-way trap.
- **Inline image paste** — paste any image (or use the toolbar button). Stored as an encrypted attachment in your vault, referenced with a short `zkp-attach:<id>` URL instead of a 100KB base64 blob.
- **Tiptap rich-text mode** now supports tables, images, and `[[wikilinks]]`. Round-trip with markdown preserves all of them.
- **History panel** — auto-saves a revision every 10 seconds while you edit (last 50 per note). View any rev, restore with confirm. Local-only.
- **Save indicator** — Saving… / Saved / Save error in the meta bar.
- **Auto-theme** on first load follows your OS `prefers-color-scheme`.
- **⌘⏎** in the editor proves the active note on Solana.

### New — Sidebar

- **Multi-select** — click Select, check notes via Cmd-click or Shift-click range, then bulk Export .md (downloads a single zip) or Delete.

### New — Settings

- **Settings panel** (⌘⇧,) — theme, auto-sync delay, network info, export vault (JSON or .md), lock vault, shortcut reference.

### New — Mobile

- **Sidebar scrolls properly** on mobile (was unbounded before).
- **Wallet bar hidden** on mobile to reduce clutter.
- **Send / Sell** toolbar buttons hidden on narrow viewports (Share stays).
- **Status bar simplified** on mobile.

### Improved — Prove flow

- Single progressive button: `Prove on Solana ↗` → `Waiting for Phantom…` → `On-chain ✓`.
- Auto-refresh on tab focus — switching tabs and back picks up newly finalized proofs.
- Sell on an unproved note now auto-runs the proof first instead of showing a hostile alert.
- Toast notifications for success and errors (with Retry).

### Improved — Language

- "End-to-end encrypted" replaces "E2E encrypted" with a hover tooltip explaining what it means in plain English.
- "On-chain" chip in the status bar has a plain-language tooltip.
- Keyboard shortcut cheat sheet lists everything by group.

### Fixed

- React hydration error caused by `<div>` descendants inside markdown `<p>` elements (WikilinkHover now uses `<span>` throughout).
- Find overlay no longer steals focus from the search input on every keystroke.
- Find overlay no longer rubber-bands the editor scroll position while you type.
- Find highlight layer wrap matches the textarea exactly (`overflow-wrap: break-word` + `scrollbar-gutter: stable`).
- Skeleton loader now appears during session-recovery reloads, not just first unlock.
- Settings shortcut moved from ⌘, to ⌘⇧, (Chrome was hijacking ⌘,).
- Markdown tables no longer get mangled going through Rich text mode and back.
- Multi-file markdown export bundles into a single .zip (Chrome was silently blocking sequential downloads).

### Infrastructure

- Toast notification system with success / error / info kinds and optional action buttons.
- Top-level ErrorBoundary — a thrown error from any component now shows a recoverable fallback instead of white-screening.
- Shared Icon module to consolidate inline SVGs.

### Testing

- 28-test Playwright bot covering load + hydration, every shortcut, find, image paste (markdown + rich text), table round-trip, mobile layout, and full keyboard interaction with no console errors.

---

## v0.1.0 — 2026-04-06

### Initial Release

**Core Vault**
- End-to-end encrypted note-taking with AES-256 encryption via libsodium
- 12-word BIP-39 seed phrase for vault creation and recovery
- Markdown editor with live preview (GitHub Flavored Markdown)
- Folder organization with nested hierarchy and drag-and-drop
- User profiles with username, bio, and profile picture
- Vault export/import as encrypted JSON backup files
- Auto-sync with cloud backup (encrypted at rest)

**Blockchain Integration**
- On-chain vault hash (SHA-256) written to Solana for tamper-proof verification
- Anchor smart contract deployed on Solana (program: `9AbLiwQ82manor3YyArrQhhpxPCFha5xbF187EtdDae5`)
- Automatic SOL funding for transaction fees (devnet/localnet)

**Wallet**
- Built-in Solana wallet derived from seed phrase
- Phantom wallet integration as alternative login method
- Send/receive SOL with transaction confirmation
- Real-time balance display
- Devnet airdrop for testing

**Marketplace**
- List notes for sale: Copies (unlimited), Original (one-time transfer), or Auction (timed bidding)
- Content preview modes: Masked (redacted structure), Partial (first N characters), Full (complete preview)
- Marketplace search and category filtering (Tutorial, Research, Template, Guide, Course, Recipe, Cheatsheet, General)
- Masked content preview shows note structure without revealing text
- Atomic on-chain payment splitting: 98% to seller, 2% marketplace fee to treasury
- Auction support with starting bid, reserve price, duration picker (1h to 7 days), live countdown, bid history, and winner settlement
- Similarity detection (trigram-based Jaccard similarity) blocks reselling of purchased content
- Purchased notes tagged and prevented from re-listing
- Marketplace analytics dashboard with transaction history and revenue stats

**Sharing**
- Share notes via link with optional NDA requirement
- Recipient can view shared content with wallet-signed NDA acknowledgment

**Security**
- All encryption/decryption happens client-side; server never sees plaintext
- Anchor program uses PDA-based access control with `has_one` constraints
- Checked arithmetic for fee calculations (overflow protection)
- Treasury address validated on-chain via constraint matching

### Known Limitations
- Auction bids are off-chain (no SOL locked during bidding); payment occurs at settlement
- Similarity detection uses word trigrams at 70% threshold; may not catch heavily rewritten content
- Phantom wallet integration requires a full wallet (not view-only)
