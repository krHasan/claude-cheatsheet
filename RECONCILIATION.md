# Reconciliation log

What each pass of `/update-commands` changed, newest first. The version in the heading is the
Claude Code build the page was verified against; it should match `version` in
`data/00-meta.js` and the reconciled-against line in `CLAUDE.md`.

---

## 2.1.353 — 2026-12-22

Full pass, 2.1.306 → 2.1.353. Verified against `claude --help` and subcommand helps, the changelog for
that window, and `/docs/en/{commands,interactive-mode,keybindings,cli-reference,sessions,remote-control,model-config,terminal-config,memory,advisor,ship-command,scheduled-tasks,setup}`.
The `2.1.353` binary only confirmed that strings exist — see the first open question.

**Removed**

- Session picker `1`–`9` — a typed number now searches instead of opening a session (v2.1.326).

**Fixed (was wrong)**

- `claude -c` — skips only background sessions that are still running; finished ones reopen (v2.1.257).
- Remote Control requirements — `DISABLE_TELEMETRY` alone no longer blocks it (v2.1.283, except with Trusted Devices);
  `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` and `CLAUDE_CODE_DISABLE_FEATURE_FLAGS` do. Ultra plan added.
- `Shift+Enter` — Apple Terminal dropped, Windows Terminal needs 1.25+, foot added, unsupported terminals named.
- `Ctrl+Enter` — backgrounds running work where it can, and interrupts only otherwise (v2.1.281).
- Auto-connect toggle values are `on` / `off` / `default`. Card 2 tip rewritten for the current resume dialogs.

**Changed**

- Models: `fable` → Fable 5.2 (v2.1.321). `00-meta.js` and the card 4 tip.
- `/advisor` — deprecated, turns off from 2027-01-05. Drop the row next pass if it is gone.
- `/remote-control <text>` now sends a message instead of naming the session; `off` disconnects (v2.1.347).
- `/tui classic` (v2.1.327), `/export` refuses an existing file (v2.1.327), `/loop` ends after 30 days (v2.1.330),
  `/tasks` lists scheduled work (v2.1.329), `/code-review --include-nits`, `/plan open`, `/mcp` subcommand arguments,
  `/config key=value` and its `/settings` alias, `claude rm` wording, tool flags among those not restored on resume.

**Added**

- Card 3: `/ship`, `/steward` (v2.1.333). Card 5: `Ctrl+X Y / O / D` for blocked actions (v2.1.345–353).
- Card 10: `AGENTS.md` (v2.1.277, missed before). Card 11: `--settings` (v2.1.321), `claude rc`, `/plan` & `/subtask`
  from a device (v2.1.345), `/focus`.

**Left alone**

- `/rename` alias `/name` — still undocumented; confirmed by running it on 2.1.353.
- `→` / `←` in the picker — not in the docs' key table, but the changelog still mentions collapsing groups (v2.1.334).
- New but niche or gated, not added: `/changelog`, `/restart`, `/access`, `/notifications`, `/tags`, `/project`,
  `/eval-builder`, `/claude-approvals`, `/motion`, `/whiteboard`, `/buddy`, `claude accept-program`,
  `claude mcp add --web`, `--allow-account-switch`, `/code-review --stack`.

**Closed**

- `Ctrl+L` — `/docs/en/keybindings` now defines `chat:clearInput` itself as a redraw that keeps input. No conflict.

**Open questions for the next pass**

- The binary is now Bun bytecode: the `type:"local",name:…` and `"ctrl+j":"chat:newline"` greps in the skill's Step 2
  match nothing. Use the changelog and `/docs/en/keybindings` instead, and update the skill.
- `/remote-control <text>`: `/docs/en/remote-control` still says it sets the title. Card follows the v2.1.347 changelog.

---

## 2.1.306 — 2026-10-21

Full pass, 2.1.281 → 2.1.306. Verified against the local `2.1.306` binary, `claude --help` and
subcommand helps, and `/docs/en/{commands,interactive-mode,cli-reference,sessions,skills,remote-control,model-config,settings-reference}`.
No 2.1.281 binary remained on disk, so new-in-window items were dated from the docs' version notes.

**Fixed (was wrong)**

- `claude project purge` → `claude purge` — the old form now only prints the rename notice.
- Card 11 `--sandbox` / `--no-sandbox` — removed in v2.1.300 (server exits with an error). Row replaced by
  `--chrome` / `--no-chrome`; sandboxing now comes from settings. Closes last pass's open question.
- Models: `sonnet` → Sonnet 5.5 (v2.1.284), `haiku` → Haiku 5.5 (v2.1.293). `00-meta.js`, card 4 tip, and the
  `Alt+T` row (no effect on any 5.5 model or Fable).

**Changed**

- Aliases recorded: `/resume` (`/continue`), `/rename` (`/name`, binary only), `/loop` (`/proactive`).
- `/effort ultracode on|off` (v2.1.284), `/doctor prompt-audit` (v2.1.283), `claude attach|logs <id|name>` (v2.1.290),
  `claude purge --dry-run` / `--all`, remote-control `-d` / `--debug=<filter>` (v2.1.282).
- `Ctrl+C` — `Up` brings a cleared draft back (v2.1.288 / v2.1.292).
- Session picker: `k` / `j` navigation and `1`–`9` to resume by position.

**Added**

- Card 2: `/subtask <task>`, and a row for resuming a still-running background session (attaches, v2.1.285).
- Card 3: `/cd <path>`. Card 8: `--desktop` (v2.1.285).

**Left alone**

- Binary-only or gated commands not added: `/focus`, `/recap` (already on card 11), `/version`, `/loops`, `/alias`,
  `/workflows`, `/artifacts`, `/list-agents`, `/desktop`, `/ultraplan`, `/pause-memory`, `/wellbeing`.
- New CLI flags not added (niche, no version note in window): `--restricted`, `--ax-screen-reader`, `--permission-prompts`.

**Open questions for the next pass**

- `Ctrl+L`: still `chat:clearInput` in the binary's Chat map, still "Redraw the screen" in the docs. Card follows the docs.

---

## 2.1.281 — 2026-09-24

Full pass, 2.1.251 → 2.1.281. Verified against the local `2.1.281` binary, `claude --help` and
subcommand helps, and `/docs/en/{commands,interactive-mode,cli-reference,sessions,skills,remote-control,model-config}`.

**Fixed (was wrong)**

- `--allowedTools` — was "Restrict tools"; it auto-approves matching tools. Restricting is `--tools`, now added.
- `/verify` — it builds and runs the app to confirm a change, not a correctness/coverage/perf check.
- `/simplify` — applies its fixes, not just suggests.
- `/security-review` — reviews the branch diff vs origin's default branch; takes no PR/path target.
- `/status` — opens Settings on the Status tab (version, model, account, connectivity).
- `/rewind 3` example dropped — the command takes no argument in either source.
- `Ctrl+W` — deletes back to whitespace, not one word.
- `--debug` — filter binds only in the `=` form; key is now `--debug=<filter>`.

**Changed**

- Models: `opus`/default → Opus 5.5 (v2.1.280), `fable` → Fable 5.1 (v2.1.257). `00-meta.js` and the card 4 tip.
- Aliases recorded: `/clear` (`/reset`, `/new`), `/usage` (+`/stats`), `/rewind` (`/checkpoint`, `/undo`), `/tasks`
  (`/bashes`), `/doctor` (`/checkup`, now a skill that can fix), `/code-review` (`/review`, effort levels),
  `/permissions` (`/allowed-tools`), `claude update` (`upgrade`), `claude stop` (`kill`).
- `/clear [name]`, `/fast on|off`, `/model best`, `/context all`, `/loop` self-pacing, `Ctrl+D` double-press,
  `Ctrl+X Ctrl+K` confirm, `Alt+T` no-op on Opus 5.5/Fable, image paste `Alt+V` on Windows/WSL, Shift+Enter
  terminal list, `claude auth status` JSON output, `claude import` gains Cursor, `--permission-mode default`.

**Added**

- Card 1: `/autocompact`, `/btw`. Card 2: `claude --resume <path>`, `/fork`, `/background`, `claude project purge`.
- Card 3: `/plan`, `/run`. Card 4: `/advisor`, `/tui`. Card 5: `Ctrl+Enter` / `Ctrl+X Ctrl+S` send-now.
- Card 6: `Option+Enter`, `Alt+Y` note. Card 8: `--tools`, `--max-turns`.
- Card 9: "Background Sessions" group — `claude agents` (moved), `attach`, `logs`, `stop`, `rm`, `respawn`.

**Open questions for the next pass**

- `Ctrl+L`: still `chat:clearInput` in the binary's Chat map, still "Redraw the screen" in the docs. Card follows the docs.
- `claude remote-control --help` no longer lists `--sandbox` / `--no-sandbox`, but the binary still parses them and
  `/docs/en/remote-control` documents them. Kept on card 11.

---

## 2.1.251 — 2026-08-31

Verified against the local `2.1.251` binary, `claude --help`, `/docs/en/commands`,
`/docs/en/interactive-mode`, and `/docs/en/sessions`.

**Removed**

- `/sessions` — not a command in any source. Replaced in the card by `/tasks`, which is what
  that row actually described (background subagents and shells).

**Changed**

- `/verify` — kept. Absent from `claude --help` and not enabled on this account, but present
  in the bundled-skill slug block and documented. Description corrected to correctness /
  coverage / performance.
- `/status` — was "login, active subagents, and background task list"; it shows model, effort
  level, session directory, and account info. The background list is `/tasks`.
- `Ctrl+T` — was "task list panel"; it toggles Claude's to-do checklist, explicitly not the
  background-task view.
- `data/00-meta.js` version 2.1.246 → 2.1.251.

**Restructured**

- New card `data/02-sessions.js` built from `/docs/en/sessions`: resume entry points, session
  picker keys, naming, branch/fork, export and transcript storage.
- `data/01-slash-session.js` → "Slash — Context & Output"; `/resume`, `/rename`, `/branch`,
  `/export` moved to the sessions card.
- `data/08-cli-flags.js` lost `-c`, `-r`, `-n`, `--fork-session`, `--from-pr` to the same
  card; its "Session Start" group is now "Launch".
- Data files renumbered so the `NN-` prefix still matches `<script>` order in `index.html`.

**Open questions for the next pass**

- `Ctrl+L`: the binary's Chat binding map has `"ctrl+l":"chat:clearInput"`, while
  `/docs/en/interactive-mode` documents it as "Redraw screen". The card follows the docs.
  Worth re-checking whether the binding or the doc moved.
