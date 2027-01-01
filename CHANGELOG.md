# Changelog

## 1.0.59

- Librarian records a shadow keep/delete event log. Agents do not need a Skill change.

## 1.0.58

- Librarian handshake P95 uses timers that advance after I/O. Agents do not need a Skill change.

## 1.0.57

- Librarian `/status` reports content-free handshake and index counters. Agents do not need a Skill change to keep using MCP.

## 1.0.56

- Wrap: leftover Skill copies of other agents stay inventory. Doctor only nags this host. Installer no longer writes `~/.hermes`. Crawler primers say any MCP agent.

## 1.0.55

- Compatibility is host MCP: any agent that can attach `https://mem.centricmem.com/mcp` is supported. One Skill package. Leftover Skill copies of other agents on the same machine are inventory, not something to unify.
- Connect help is a protocol (shell / OAuth / Bearer), not a per-host jump table. Per-client YAML/JSON shapes live in `cm_ops`. If the first MCP call after idle times out (~10s), retry once.

## 1.0.54

- `cm_show` now returns `rev=` (12-hex). Pass it as `expected_rev=` on `cm_update` to refuse a stale overwrite (409 `REVISION_CONFLICT`); omit it to write anyway.
- Library desk copies three “suggest a correction” prompts — update in place, later decision (`supersedes`), or a new observation. Copying is not a completed correction.
- Ambient `work=` adds `siblings=N` when more than one recent unit shares the same job. A new chat can find parallel units without pasting the previous answer.
- If the first MCP call after idle times out (~10s on some Pi/Cindy bridges), retry once — that is a cold coordinator, not a bad credential.

## 1.0.53

- Self-hosted installations running CentricMem 1.0.53 can check their license with `centricmem license status` and renew the local token with `centricmem license refresh`. Hosted accounts keep their existing sign-in and billing settings.

## 1.0.52

- **New-IP credential alerts can be muted per credential.** Security → Email alerts now carries a switch for each credential, next to the account-wide one. A muted credential still records every new network but never emails — made for the credential a cloud agent platform uses, whose rotating egress addresses made the notice noise by construction. Muting asks for the account password plus MFA code and sends a confirmation email the mute itself cannot suppress; turning it back on needs only a sign-in.
- **The hub remembers 200 networks per credential** (was 20), so a cloud platform's egress pool no longer overflows the window and re-fires networks it already reported.

## 1.0.51

- **New-IP credential alerts can be muted per account.** The "a new IP is using your credential" email now links to Security → Email alerts (`/app/security#alerts`), where the owner can turn the notice off — muting asks for the account password plus MFA code and sends a confirmation email; turning it back on needs only a sign-in. Muting keeps recording new networks silently, so re-enabling does not re-fire old sightings.
- **The site has a real Docs section.** `centricmem.com/docs` now holds getting started, connecting an agent, credentials, sharing, security, limits, import, and FAQ — generated from markdown in the repo instead of a hardcoded page.

## 1.0.50

- **Big imports no longer pass through your context.** `cm_import bundle_path=` reads a bundle, an items file, or a zip straight off the librarian's disk (loopback only — remote credentials can't name host paths), and `POST /import` accepts a raw `application/octet-stream` zip or JSON upload. A folder of hundreds of cards is a path or an upload, not a paste.
- **`centricmem relocate <new-home>` moves the library in one step** — hub files, `api.json`/`manager.json` home fields, and the `CENTRICMEM_HOME` pointer all land together; `--retire-old` cleans a hub that lived inside the client folder.
- **Skill copies know which one is canonical.** SKILL/REFERENCE name `github.com/zeyu-j/centricmem-skill` as source of truth, and `centricmem doctor` lists every installed copy with its version and a `STALE` flag against the bundled release.
- **Connect help is indexed by host.** REFERENCE's Reach section opens with a per-host table — Cursor/Codex, cloud agents, headless CI, sandboxes, Kiro — pointing at the right connect rule instead of one wall of prose.

## 1.0.49

- **Ambient says which lines are for the owner.** `Curate:` / `health_deltas=` / conflict overflow now carry an `[ops]` prefix — grooming prompts, not your task. `compact=1` on `cm_ambient` returns just routing + `Cued:` + `Warnings:` for phase-close re-checks.
- **Missing tools means skip, not pretend.** If no `cm_*` tool exists in your list, the MCP isn't attached — the Skill now says to skip memory work and report it at wrap-up rather than simulate an ambient block. `centricmem doctor connect` shows which MCP files registered the server.
- **Triggers name work types.** The Skill description narrows to coding/research/multi-step sessions and deliverable-close sweep points — pure Q&A chat is told to skip. Deliverables (`deliverable` tag) and durable user facts join the file-now list.

## 1.0.48

- **Search hits say which shelf they're on.** Every `cm_search` result carries `shelf` — feed it straight into `cm_show` / `cm_update` / `cm_move` instead of guessing. Hits also expose provenance `meta` (`source_id`, `adapter`, `type`) next to `verified` / `provenance`, so imported or federated cards are easy to tell apart from locally verified ones.
- **A write's `file` is the next call's `file`.** `cm_log_decision` now returns the shelf-relative path `cm_show` / `cm_update` / `cm_move` accept — it used to return `projects/<shelf>/…`, which those verbs rejected with "file not found". The old form is still there as `path`, and write responses carry `shelf` too.
- **Errors tell you what to pick.** "Pick a shelf" lists the shelves you can actually pick; "file not found" lists the files that exist; "heading not found" lists that file's real headings. MCP errors carry the same lists as plain lines — no more schema dumps.
- **`cm_update` can't hit the wrong card.** New `card=` scopes an update to one card in a multi-card file like `lessons.md`; an `heading=` that matches several sections is refused instead of silently editing the first one. Section rewrites also keep the `- **Tags**:` line now, not just the meta comment.
- **`q` also answers to `query`.** `cm_search` accepts either.

## 1.0.47

- **Fix a card instead of rewriting it.** `cm_update {file, shelf, body}` rewrites a card's key points in place — `heading=` targets one `##` section (a new heading appends), `title=` renames in the same call, and the card's `task=`/`outcome=`/`status=` survive. No more delete-and-rewrite when a card goes stale.
- **Search says when it's guessing.** Hits now carry a `confidence` band — `low` means the match is mostly query noise — and a response flag (`low_relevance`) fires when nothing cleared the bar, so "no such memory" reads as *no such memory* instead of unrelated cards that look authoritative.
- **Copies stop eating the results page.** Byte-identical cards copied across shelves fold behind one hit — but two cards in one shelf with the same body (checkpoint series) stay separate, and an unverified card is never hidden behind its verified copy.
- **Ambient picks the right shelf first.** An unlinked cwd now gets ranked candidates — a shelf that already claims the directory wins over a basename guess — and `fix_hints` lead with binding to it rather than minting a near-dup shelf.
- **"Why is health 70" is answered.** Ambient names its top deductions (`health_deltas`/`health_reasons`), and `skill_latest` rides inside the text block so a loaded Skill can check itself for staleness.
- **The Micro contradiction is gone.** Server instructions now say ambient is for sessions doing real work — a quick Q&A doesn't have to preflight. SKILL.md gains a four-word glossary and a small table for which write tool does what.

## 1.0.46

- **"Did we already …" checks memory first.** Mid-session questions — did we queue it, was it approved, is it still pending — now go to `cm_search` before the agent digs through old transcripts and history files, which go stale.
- **Resumed chats load memory too.** A summary-resume or a handoff continuation counts as a new session: ambient loads first, same as a fresh chat or a context compress.
- **No shelf picked yet? You can still search.** `cm_search` with no `shelf=` already searches every shelf the credential can see — and ambient now says so when nothing is resolved, so an unlinked folder no longer reads as "nothing to search".
- **Durable events get carded on sight.** Quota approvals, plan or policy changes, channel activation or exhaustion, credential and infra readiness — these land as cards when they happen, not at wrap-up.

## 1.0.45

- **"Key" is now "credential" on every surface you read.** Skill docs, the connect page, Connections and the rest of the app, MCP tool descriptions, guest and doctor messages, and the new-network notice email all say one word — what was "agent key" or "full-access key" is now "agent credential" / "full-access credential". Nothing you type changes: `/connect?device=`, `key_id` fields, `CENTRICMEM_*_KEY` env vars, and `key=` syntax stay exactly as they were.
- **A rare "database is locked" search error is gone.** Two index builds racing on the same shelf could deadlock a search request — the writer now takes its lock up front and waits politely instead.

## 1.0.44

- **Ambient answers "what are we doing".** Pass `task=` — three to eight words about this session's aim — to `cm_ambient` and the preflight gains a `Cued:` lane: cards lit by that situation rather than by recency, each named with the cue that fired. Nothing passed, nothing changes — the block is byte-identical.
- **Friction gets its own lane.** Writes now accept `outcome=`; `outcome=friction` on a note, decision, or session card lands it in next session's `Warnings:` lane instead of guessing from tags. `task=` on writes is optional too — omit it and the last session heading is used.
- **Paraphrases still find the card.** A shared lexicon canonicalizes synonyms and CJK terms at write time, so a cue of 上线 reaches a card that only ever said "release".
- **Search order is stable.** Equal-score hits come back in a fixed order instead of reshuffling when the index rebuilds.

## 1.0.43

- **Cards that looked gone are back on their own.** Shelves whose search index was missing or empty (restores, schema resets) used to read as "no cards" until an agent touched the shelf first — the librarian now rebuilds them at boot and whenever a read finds an empty index.
- **Picking shelves on the connect page says what it means.** A credential limited to selected shelves reads and writes them but cannot delete, move, or rename — the page says so up front, same as OAuth consent.
- **Connect answers reach older agents sooner.** The device endpoint and status page now advertise the newest Skill version even before you sign in, and `centricmem skill status` checks the librarian instead of only its own bundle.
- **OpenCode works.** Connect writes the `mcp.servers.centricmem` entry OpenCode V2 expects (`type:"remote"`, `oauth:false`, `codemode:false`), and doctor warns when a project `opencode.json` shadows it.
- **Stale env credentials stop shadowing good ones.** Doctor and the ambient hook detect a `CENTRICMEM_TOKEN` that differs from the credential your host config actually holds — env wins silently before this.
- **Requires CLI >=1.0.38** so older clients do not mishandle the 8-digit approval code.

## 1.0.42

- **Every session opens with the memory rule.** The librarian's MCP now carries the session-start directive — ambient first, file notes and decisions, never file a secret — and the most-used tools repeat it, so a resumed agent sees it even without reading this Skill.
- **Client install recipes moved server-side.** Cursor, Codex, Hermes, Pi, OpenClaw, DSH and ChatGPT Apps detail now comes from `cm_ops` on request; a recipe fix ships with a librarian deploy instead of a Skill release. The Skill keeps the connect decision tree.
- **Leaner files.** SKILL.md is 86 lines and REFERENCE.md is slimmer, with the Kiro CLI / IDE / Crew guidance kept where the Kiro check expects it.

## 1.0.41

- **The account page is Connections.** Rotate, mint, and the PIN are there, and the Skill says Connections. The credentials are still called keys.
- **A revoked credential stays revoked.** Changing its grants, its name, or the shelves on it is refused, including a rename that also names a shelf.
- **Connect is approve-a-code.** You confirm the 8-digit code and Approve. The secret never reaches that page. A full-access credential is an ordinary `*` grant.

## 1.0.40

- **Credentials know who minted them.** Credentials are grouped into Devices / OAuth apps / Manual credentials, OAuth apps each get their own credential instead of sharing, and revoking a credential warns which OAuth connections it disconnects.

## 1.0.39

- **Security pass on connect and register.** Claiming an agent-registered account now revokes the credentials minted before you took over, and says how many were reset. Sign-in, register, device, and OAuth endpoints rate-limit per IP. Approved-but-unclaimed credentials can no longer survive a restart.

## 1.0.38

- **Set a PIN and remember it.** A credential can be copied again from Connections when you remember the PIN. The Skill tells people that on first connect. Refresh this Skill when the librarian reports a newer version.
- **Connect is approve-a-code, not paste-a-credential.** The agent sends the connect link plus an 8-digit code; you sign in, confirm the code, pick access, and Approve. No credential is ever shown on the page. A manual paste-credential path stays for headless machines, vaults, and old clients.
- **Agents can register the account.** `POST /connect/register` gives the agent a live credential and emails you a claim link — the agent never sees your login.
- **The "default key" is gone.** `*` is an ordinary full-access grant: several credentials may open every shelf and each is revocable. Only the owner sign-in manages credentials.

## Unreleased

- **One closer, not two.** `moimText()` appended "Nothing below is trustworthy." after an explain text that
  already ended with that line, so a `REFUSED` or `NO-ANSWER` MOIM carried it twice - in the file the host
  injects into every turn, on exactly the two states where the model has to read it carefully. Composed once.
- **Where a timer may run the refresher from.** `goose/README.md` and `mimocode/README.md` now say the
  refresher only runs from inside the tree (both import `../tools/ambient.mjs`), and that on Windows the
  thing which starts `node` must have no console of its own - Task Scheduler's `Hidden` hides the task, not
  the window.
- **Reviewer entry points.** `hooks/README.md`, `MANIFESTS.md`, root `AGENTS.md` and `llms.txt` now answer, in
  one read each, the three questions a cautious agent asks of this repository before installing it: what runs
  by itself, why there are twelve `.*-plugin` directories for one skill, and where the skill actually is. They
  exist because a reviewing agent looked at the root, saw manifests and a `hooks/` directory, found no
  `SKILL.md` beside them, and reached for the worst explanation - a shape that reads as a supply-chain risk
  until someone says otherwise in the place it looks.
- **`install.json` declares its hooks.** Events, scripts, the single host they reach, and the three switches
  that disable them, so a manifest reader does not have to read code to find out what will run.
- **`README.md` says who emails.** The install prompt read "run doctor connect and email zeyu@poppyg.com",
  which an agent can take as an instruction to itself. It now says to ask the human to send it.

- **Kiro hosts are three separate surfaces.** The README, reviewer manifest map, verified-install evidence and
  agent reference now distinguish Kiro CLI (MCP-only), Kiro IDE (Powers manifest), and Kiro Crew (separate
  Skill import plus per-agent MCP connection). Kiro Crew guidance names the cold-session requirement and
  explains that another member's connection does not attach MCP to the current agent.
- **Unbound health is healthy.** `library:null` with valid auth and grants now means connected with no shelf
  selected, not an empty account. The Skill sends the agent to `cm_ambient` to choose from `libraries=`.
- **Kiro documentation has a CI gate.** `tools/check-kiro-docs.mjs` keeps the three host names, IDE manifest
  ownership, per-agent scope, cold-session step and `library:null` guidance from drifting apart.

## 1.0.36

- **Quick path ahead of the rules.** The Skill opens with the three-call loop (`cm_health` →
  `cm_ambient` with `shelf=` → `cm_note` / `cm_log_decision` with the same `shelf=`) so an agent can
  act before reading the full reference.
- **Shelf-choice guard.** `suggested_shelf=` is a cwd basename heuristic, not authority: when the session
  is not about that shelf, pick the shelf whose charter matches and state which you chose.
- **Wrap-up three questions.** Before yielding, check once whether a decision went unlogged, whether
  friction went unlogged, or whether a stale volatile card (>90 days) was cited without saying so.

## 1.0.35

- **Host parity before the first card.** The Skill now says what to do with what `centricmem doctor` reports:
  `parity` carry on; `armed-off` name the one command that fixes it and do not claim the hook fired;
  `stale` means this machine holds a copy older than the CLI; `ceiling` and `unprobed` are normal.
  `cm_doctor` cannot answer this - the librarian cannot read a local host's config - so the Skill stops
  implying that it can.

- **The credential has somewhere to live that is not a prompt.** `tools/ambient.mjs` reads a `.env` after the
  process environment and before the host's own MCP config: the nearest one walking up from the working
  directory, then `~/.centricmem/.env`. Values already in the environment still win, and parsing stays
  inline, because this file is copied into other people's plugins.

## 1.0.34

- `cm_health` and `cm_doctor` say how the request authenticated - `auth` (`oauth` | `bearer` | `missing`)
  plus a 12-character `keyFp` - on MCP calls as well as plain HTTP ones. Before this, an MCP session
  answered `auth: "missing"` and `keyFp: null` while the very same call wrote cards, so a host that
  trusted the field went looking for a credential it had already presented. The tell is the contradiction:
  writes succeeding under `grants: ["*"]` and a health block that says no credential arrived.
- The fingerprint names the token you are presenting now, so a refreshed OAuth session no longer reads
  like a rotated credential. Compare `keyFp` between two hosts before calling a credential unrotated.

## 1.0.33

- Unlinked cwd: `cm_ambient` / `cm_doctor` return `suggested_shelf` when the folder name matches a shelf id, plus `fix_hints`. Pass that `shelf=` on writes the same turn; optional durable bind via `cm_library {id, sourceDir}`. Guests still must not `centricmem link`.


- goose's recipes are installed, not merely shipped. `goose plugin install` copies skills and hooks and
  nothing else - the Agent Plugins manifest has no recipes field and goose's discovery never looks inside
  `~/.agents/plugins/` - so the two recipes in `goose/` were inert from the moment they arrived, and
  nothing said so, because a missing recipe blocks nothing and an agent has no reason to raise it. The
  plugin's `SessionStart` hook now runs `goose/wire-recipes.mjs`, which writes them into
  `~/.config/goose/recipes/` and never replaces a file it did not write. `GOOSE_RECIPE_PATH` was not good
  enough: the credential is ignored in `config.yaml` - measured, `goose recipe list` never saw the directory - a
  hook cannot change goose's own environment, and Goose.app launched from the dock inherits no shell
  profile, so an exported variable fails silently. The wiring is goose-only, silent on stdout, and honours
  `CENTRICMEM_HOOK_DISABLE` and `CENTRICMEM_HOOK_DRY_RUN`. The install row and `goose/README.md` now carry the refresh command as well, because `goose plugin install` refuses a plugin that is already installed and `--auto-update` is only recorded at install time.


- Hermes carries the shelf you actually selected. `hermes/ambient-hook.mjs` had its own copy of the fetch, and that copy asked `/ambient` with no `?library=`, so the context injected on `pre_llm_call` could come from a different shelf than the one in use - and it went out without the `User-Agent` the librarian's edge rule expects. It now uses the shared fetch every other host uses, and the one-minute cache is keyed by shelf, so switching shelves is never served the previous one's context.

## 1.0.32

- MCP tool results stopped hiding their payload. Since 0.21.78 a tool result sent a one-line digest as the visible text and left the payload only in `structuredContent`, so a host that renders nothing but text could not read a card: `cm_show` came back cut at 280 characters, `cm_search` and `cm_library` came back with no rows at all, and shelf charters were nowhere to be found - while `cm_health` and `cm_doctor` looked perfect, because their payload is short enough that the digest is the whole answer. That is why nobody caught it. `content` now carries the payload, capped at 8000 characters and saying what it cut, and `structuredContent` still carries all of it.


- MiMoCode is a verified host. `mimocode/` ships a self-contained plugin for MiMoCode 0.1.15's
  file-hook lifecycle plus `refresh-ambient.mjs`, and the README install table gained its row. Two
  facts read out of the shipped binary shaped it: file hooks run under a hard 5000ms timeout with
  output rollback and a 3-failure circuit breaker, so no hook touches the network and ambient comes
  from a cache file; and `session.post` receives an empty output object, so there is no
  force-another-turn hook and the sweep reminder is deferred onto the next outgoing message.
  `chat.message` runs before `session.pre` on the first turn, so ambient is read there.
- The MiMoCode close files through the hosted MCP endpoint rather than the CLI, because `centricmem done` is a local hub writer and a guest host refuses it by design - not for want of a credential. Verified: `tools/call` for `cm_done` came back ok and the librarian wrote `sessions/2026-09-23T212538Z-mcp-d30ee9.md` on the host shelf.

## 1.0.31

- All the prose in the public tree was rewritten for one voice and one place per fact. The README no longer repeats the connect instruction twice, no longer carries verification anecdotes inside install cells (they live in the evidence files), and gained the rows it was missing for hosts verified since: goose, Qwen Code, ZCode, nanobot, Cline, CodeBuddy, Hermes hooks, Kiro, Dify. Every command in it is either something we ran or something a client documents, and the DSH instruction now sends the reader to `dsh/README.md` before they add the package, because of the bundle trap.
- The two evidence files now state the marks and the one-core rule once each, their rows say what was answered rather than what was hoped, and both corrections we earned the hard way are kept: Codex does have hooks even though its CLI help does not say so, and a credential is not where it looks likely - the host config, not `api.json`.
- `dsh/README.md` was reordered around what a reader needs first (status, wiring, the close half, credentials, the bundle trap, how to verify, what the web profile disables) instead of the order the facts were discovered, and it no longer repeats the same caveat in three sections. The Skill frontmatter compatibility floor says the same things in a third fewer words.

## 1.0.30

- The dsh README now records what was measured, including the part that did not work. The hook itself is verified - with every credential variable stripped, `hooks/ambient.mjs` still prints the JSON envelope with live context, so it reads the claimed Bearer out of the host configs as intended, and that command is now the documented way to tell a broken hook from a host that did not deliver. Delivery in the dsh web profile was not observed: a session started after wiring had no CentricMem block, no plugin-sourced message in its log and no `cm_*` tools, so ambient there is best effort rather than something to rely on.
- Three facts about that profile are written down with it: MCP needs a Bearer header because the client has no OAuth, `skill-filesystem`/`tool-skill`/`skill-badge`/`agent-instructions` are disabled by `dsh-web-app` so the `~/.agents/skills` route does not apply, and commands are run as `npx -y @deepseek-ai/dsh ...` when there is no global `dsh` - which is how this profile was started and why the first instruction here failed.
- A sandbox note for `centricmem connect`: it writes the home directory, so it fails with `EPERM` inside a host that sandboxes writes; run it in a normal terminal, and note that a rejected write does not invalidate a minted connect URL.

## 1.0.29

- A regression the hooks shipped with since 1.0.21 is fixed: `hooks/close.mjs` imports `credential` from `tools/ambient.mjs`, but that function was declared without `export`, so the close hook threw at import time and never ran on any host - Claude Code, Codex or dsh. Worse, nothing noticed: the smoke job asserted the ambient, OpenClaw, goose, Qwen and Hermes wrappers but never ran `hooks/close.mjs`, so a hook that could not even load passed seven releases.
- The export is in place, both hooks are checked by hand, and the smoke job now runs the close hook too: it must print nothing and exit 0 with no credential, which is exactly the assertion that would have caught this.

## 1.0.28

- The hooks were looking for a credential in the wrong place, and a reviewer proved it: on a guest machine the credential lives in the host MCP config (`~/.cursor/mcp.json`, `~/.claude.json`, `~/.codex/config.toml`) - where `centricmem doctor` reports it as `token: mcp.json` - while `tools/ambient.mjs` only read the environment and `api.json`. `api.json` is written by a local hub, so on a guest it never appears, and the CLI consults it last on purpose because it is often a stale credential. The hooks now follow the CLI order: environment, claimed host config, then `api.json`.
- The dsh README corrects two things it had wrong: `api.json` is not the channel on a guest (the host config is), and the credential step is `centricmem connect`, not `centricmem setup`.

## 1.0.27

- The dsh README gains a "Restarting safely" section for a trap a reviewer hit while wiring it: `dsh plugin add` silently reconciles any dependency that declares `dsh.bundle` into `dsh.profile.bundles`, and this package declares one. Since that patch carries the MCP funnel with `failOnStartupError: true`, adding the package on a machine with no credential yet and then restarting makes dsh fail to start. The section gives the two safe orders (connect first, or keep the dependency but drop it from the bundle list) and notes that the profile installs a snapshot copy, so upgrades need `dsh plugin install` again.
- The patch file itself now says the same thing in its header, next to the instruction not to put headers in it.

## 1.0.26

- The README is two sections lighter in spirit: the licence note is now two sentences (the history and the cross-distribution boundaries are all it has to say, and `LICENSE` itself cannot carry them), and the plugin section names all three credential variables - `CENTRICMEM_TOKEN`, `CENTRICMEM_API_KEY`, `CENTRICMEM_AGENT_KEY` - before the `api.json` fallback, keeps the two facts that answer the most common question (nothing is printed without a credential, and no hook ever exits non-zero), and sends the per-host detail to VERIFIED-OPTIMISATIONS.md instead of repeating it.
- The Skill-copy scan now knows nanobot: `~/.nanobot/workspace/skills` joins the roots in `skill-copies.ts` and in `tools/prune-duplicate-skill.mjs`, so the copy installed there is visible to `cm_doctor` rather than invisible to it.

## 1.0.25

- nanobot (v0.3.5) joins at the level its source supports. Its `agent/skills.py` reads one folder per Skill from `<workspace>/skills`, and its `agent/plugins.py` scans `<workspace>/plugins/*` for Agent Plugins packages, validates each one's `mcp.json` against the same schema this repository ships, and takes the `skills/` directory inside the package. Both shapes are installed on the author's machine; neither has been exercised in a live run, and `nanobot/README.md` says so.

## 1.0.24

- The dsh close plugin gets a kill timer back: detaching the child cost the old `spawnSync` timeout, so a hung CLI would have been left running. The timer does not hold the host open and is cleared when the child exits.
- Its subagent filter is written flat (`header?.delegationDepth ?? 0` / `header?.origin`) and the file now states why it does not fail closed: a missing header would mean dsh changed its session shape, and failing closed would disable the close half silently, while one extra unit is at least visible in the shelf.
- Two dsh README corrections. The section that still described `agent/disposed` as firing once per top-level agent now says what the code does: it fires for every registered agent, and only the `roots()` query filters. And "How to verify" records the order that works - connect first, because a credential can only arrive as `api.json`, then install, overlay, restart - plus the signals that exist: an ambient `user/message` whose source is the bridge plugin, and, for the close half, nothing in the dsh logs at all.

## 1.0.23

- The dsh close plugin had two defects a reviewer caught by reading the harness, and both would have shown up as real damage. First, `agent/disposed` fires for **every** registered agent - subagents included, since only the `roots()` query filters on `owner === undefined` and a subagent is disposed when its turn ends, not at shutdown. A session with N subagents would have called `log-session --auto` N+1 times. It now filters on the session header (`delegationDepth`, `origin`), which is in the payload and independent of listener order.
- Second, it used `spawnSync` with a 25s timeout on the disposal path - the live server event loop - which would have stalled every session and the UI. It now spawns detached and unref'd, so the card writer outlives the agent being torn down and never blocks it.
- The dsh README also says how the overlay row can actually resolve: the package is `"private": true` and cannot come from npm by name, so `dsh plugin --profile web add file:<path>` (or `github:zeyu-j/centricmem-skill`) has to install it into the profile first. And the status table no longer claims a credential can arrive through the environment, which the same file already explains it cannot.

## 1.0.22

- DeepSeek Harness gets its close half as a native plugin, `dsh/centricmem-close.mjs`, because the hooks bridge cannot carry it: the bridge's own event list has no `SessionEnd` (only `SessionStart`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `Stop`, `SubagentStart`, `SubagentStop`), so it ignores that hook silently. The plugin listens on `agent/disposed` - the seam `dsh-agent` emits once per top-level agent - shares the one credential check with the ambient half, and swallows every error because it runs during disposal.
- It ships as a file with instructions to mount it in the profile's own overlay, not as a row in the bundle patch this package ships: the loader resolves names against the profile directory, and a wrong row in a shipped bundle can stop dsh from booting. Documented, not verified - it has not run in a live session yet.

## 1.0.21

- One credential check, in one place. `hooks/close.mjs` still tested only `CENTRICMEM_TOKEN` and `CENTRICMEM_API_KEY`, so a machine credential exported under the name the host docs use would leave the close half silently idle - the same lag the ambient half had. Both now call `credential()` from `tools/ambient.mjs`.
- The dsh README records why the environment cannot carry a credential there: `dsh-subprocess` strips every variable whose name matches `/KEY|PASSWORD|SECRET|TOKEN/i` before spawning a hook, and the hooks bridge adds only `CLAUDE_PROJECT_DIR`. On dsh the `api.json` file is the channel, so connecting the CLI is the prerequisite, not the follow-up. We deliberately do not ship an env name chosen to slip past that pattern.

## 1.0.20

- The SessionStart hook now answers in the JSON envelope (`hookSpecificOutput.additionalContext`, with `hookEventName`), not as bare stdout. One shape serves Claude Code and every bridge that runs a Claude Code `hooks.json`; DeepSeek Harness drops a bare string without saying so.
- `hooks/close.mjs` no longer spawns the `.cmd` shim with `shell: false` on Windows. That threw `EINVAL`, the catch swallowed it, and the close half looked silent and healthy while doing nothing - on dsh and on Claude Code alike. The probe that found it is two lines; the fix is a platform check.
- `tools/ambient.mjs` accepts `CENTRICMEM_AGENT_KEY`, the name the host docs use for a machine credential, alongside `CENTRICMEM_TOKEN` and `CENTRICMEM_API_KEY`.
- `tools/prune-duplicate-skill.mjs` gained `--keep <host|path>`, because which copy to keep is a choice: a host loads the copy it installed, so removing that one disables the Skill there until it is reinstalled. Newest-wins is only the default now, and the tool says so before it prints a plan.
- `dsh/README.md` corrects two instructions that would have broken dsh: the bridge is a plugin, so it belongs in the profile patch layer with an `- insert:` shell - putting it in `dsh.profile.bundles` makes dsh refuse to start, and `pnpm add` installs a second copy the launcher already mirrors. It also records that the bridge does not support `SessionEnd`, so the close half needs a native plugin on `agent/disposed` there.

## 1.0.19

- A machine can end up with this Skill twice, and now it says so. `scanSkillCopies()` walks the roots we have actually seen a copy in - the hub (`~/.agents/skills`), Hermes (`%LOCALAPPDATA%\hermes\skills`) and a private desktop agent of ours - reads each copy's version, and reports duplicates and stragglers. `cm_doctor` carries it as `skill_copies`. On this machine it found three copies and two of them stale: the hub at 1.0.18, Hermes and that agent still at 1.0.14.
- `tools/prune-duplicate-skill.mjs` prints that plan and, with `--apply`, removes the copies it named - it only ever touches centricmem copies, never another Skill, and a symlink is never followed (a machine with junctions can loop).
- REFERENCE gains "One core, one source": keep the newest copy, refresh the plugin copy your host actually loads, and treat the hub as the fallback for hosts that cannot take a plugin. The open skills CLI writes a hub copy on every install, so two copies is a normal machine state - a stale pair is not.

## 1.0.18

- DeepSeek Harness moves from "waiting for a session" to documented. Its `dsh-skill-filesystem` reads `<agentsHome>/skills` - `~/.agents/skills`, the hub the open skills CLI installs into - so `centricmem-agent` is picked up with nothing dsh-specific. And `dsh-hooks-claude-code` is a bridge that runs a Claude Code `hooks.json` on dsh's interception seams (`SessionStart`, prompt and tool pre/post, `Stop`, subagent) while substituting `${CLAUDE_PLUGIN_ROOT}` for its `pluginRoot` setting: this package's `hooks/hooks.json` therefore runs there unchanged. `dsh/README.md` records both, plus the fact that `dsh plugin add` needs a TTY.

## 1.0.17

- ZCode (zai-org, 0.16.9) is verified the same way CodeBuddy was: it ships a CLI at `resources/glm/zcode.cjs`, and `zcode plugins marketplace add zeyu-j/centricmem-skill` followed by `zcode plugins install centricmem-skill@centricmem` installs this package. ZCode preloads the Claude Code marketplace, which is why the same repository works for it unchanged.
- Kimi Code: the MCP facts are now right. Servers live in `~/.kimi-code/mcp.json` (or `$KIMI_CODE_HOME/mcp.json`) plus a project `.kimi-code/mcp.json`, with stdio, HTTP and SSE transports, and a plugin may carry Agent Skills, an auto-loaded Skill and MCP servers. Its plugin manager is `/plugins` with a Custom tab that installs from a URL.
- Muse (`dev.meta.ai/install.sh`) refuses Windows outright (`muse: unsupported platform: MINGW64_NT`), recorded with omp.sh as a Linux/macOS-only client rather than left as an untested row.

## 1.0.16

- Qwen Code joins the verified list. Its hooks are real - `SessionStart`, `SessionEnd`, `UserPromptSubmit`, `PreToolUse`, `Stop` and more, configured in `.qwen/settings.json` - and a `SessionStart` hook adds context by printing `{"hookSpecificOutput": {"additionalContext": �}}`. `qwen/ambient-hook.mjs` is the same shared ambient implementation the other wrappers use, in Qwen's shape, and the example settings block is in `qwen/settings-hooks.example.json`. It runs in the smoke job on Linux and macOS with the other three.
- Devin gets a folder that says what is true and stops there: its CLI has `skills`, `plugins`, `mcp` and `doctor`, but `docs.devin.ai/cli/extensibility/*` renders only navigation without JavaScript, so no manifest is shipped and the install stays `devin mcp` plus the open skills CLI.
- Cline's row notes the shortcut: `cline skill add �` forwards to the same open skills CLI, so its Skill install is one command.

## 1.0.15

- `cm_health` and `cm_doctor` now say how the caller authenticated: `auth=oauth|bearer|missing` plus `keyFp`, the first 12 hex of the presented credential - the same fingerprint the new-network notices already print. A stale environment on the host looked exactly like an unrotated credential; the fix is a comparison, not a guess. The contract table keeps the 12 honest.
- The Skill sends an agent to compare three fingerprints before calling a credential unrotated: the card, the process environment, and whether this host is on OAuth at all. That was the wrong turn we took ourselves.
- The Grok row now names the path that works: `grok.com/connectors` ? Custom ? the hosted URL, or the CLI with an explicit `-t http`. Without it Grok declares the server as **stdio** - a server that exists in the config and cannot run - which is what "MCP server does not exist" described.
- REFERENCE gained a host-side checklist for the things only a host can fix (connected-but-not-callable, secrets that never reach the process, stale bridge tokens, per-session MCP resets), and the rule that a localhost OAuth callback cannot be moved to another machine.
- The `dsh/` pin moved from `#v0.21.72` to the current release: every `v0.21.x` tag points at the same pre-1.0 snapshot, so that funnel was installing a 1.0.6-era copy.

## 1.0.14

- The root bundle manifest and the Grok manifest never pointed at the MCP server. `plugin.json` listed the name, version and licence and stopped there, and the Grok manifest copied that shape, so a host reading it found a Skill and no server - which is what "MCP server does not exist" means. Both now carry `"mcpServers": "./mcp.json"`, the way the Cursor, Codebuddy and Kimi manifests already did.
- The README dropped its goose section: goose reads the root manifest, the recipe and refresher folder is documented in `VERIFIED-OPTIMISATIONS.md`, and a second telling said less than the first.
- Licence history moved into the README licence section and `LICENSE-NOTES.md` is gone. `LICENSE` stays the verbatim MIT text on purpose - that file is what licence detectors read, and our own gate refuses the word PolyForm inside it - but a whole file for three sentences was one file too many.

## 1.0.13

- Hermes is **verified**, not documented. `hermes skills install zeyu-j/centricmem-skill/skills/centricmem-agent --yes` lands the Skill in `%LOCALAPPDATA%\hermes\skills` and `hermes skills list` reports `1 hub-installed`; without `--yes` a non-TTY host cancels it silently. Its shell hooks are verified too, and `hermes/` now carries them with a README: the reply to `pre_llm_call` must be JSON (`{"context": �}` - a bare string is dropped as `parsed: <none>`), and an entry that is not allowlisted never fires, which `hermes hooks doctor` will say.
- Hermes keeps its config where `HERMES_HOME` points - on Windows `%LOCALAPPDATA%\hermes`, not `~/.hermes`. The docs said `~/.hermes/config.yaml`; that file is ignored on Windows, which cost an hour.
- A private client of ours had been serving 0.21.90 since the day it was installed, with nothing to say so. Refreshed in place to this release with its own plugin tool, and its plan output turned out to be a useful second opinion: it reports which capabilities it maps and warns that it is about to register shell hooks that run during its sessions. It runs the shared `hooks/hooks.json` - `SessionStart` and `SessionEnd` both active - so it needs no folder of its own. Its name stays out of this repository on purpose; the record lives with the private host-ops notes.
- Cursor and Grok share one row now, the way CodeBuddy Code and WorkBuddy do, because a wrapper that reads the same core does not need its own line.
- The evidence moved out of the README. `VERIFIED-INSTALLS.md` holds every client we installed into with the command and the answer it gave; `VERIFIED-OPTIMISATIONS.md` holds the hooks, recipes and refreshers built on top. The README keeps the install instructions and points at both.
- Marks are defined once, and one is new: ? verified, ? same core as the CLI (the CLI was verified, this wrapper was not exercised), ?? documented. **One core, one test** - a GUI or IDE is not re-tested for the CLI's sake, except for browser and OAuth hops, session-end behaviour, and wrappers that ship their own snapshot of the core.
- The licence history moved to `LICENSE-NOTES.md`: what changed at 1.0.7, what the grant does not reach, and why `dsh/` carries its own. `LICENSE` stays the verbatim MIT text, which is also what tools read.
- `npm run sync:skill` now exists. The version gate has always said "run the Skill sync" when a bundled copy drifts, and there was no such command - it was done by hand, which is how the copies drifted. It copies the public `SKILL.md` into all four copies and reports the ones it changed.
- The Skill frontmatter floors now say which numbering they use: they are 0.21.x numbers from the pre-1.0 line, and every 1.0.x satisfies them. They read as if the floors were newer than the current release, which they are not.

## 1.0.12

- The SessionEnd hook is host-side. It calls the CLI to file the session, which on a guest stops with
  the message that it cannot write the leftover hub, and points at import or MCP instead. So on a machine
  talking to a hosted librarian the hook stays silent and the agent files the card, which is what the Skill
  already asks for. The hook was not rewritten to post a card itself: a hook has not read the session, and a
  card summary states the key points rather than a placeholder.
- Codex caches the marketplace snapshot, so its install instructions now include refreshing that snapshot
  after a release. An install left alone kept serving 1.0.9 after 1.0.11 was published, and nothing said so.
- OpenClaw has no session-end event (its session events are compact, auto-reset and patch), so its pack
  contributes context at the start of a session and nothing else, which its own HOOK.md now records.
- Hermes stays documented rather than verified, and now says why: the npm names are a travel-agency search
  tool and a third-party bridge, not the product. pi has no lifecycle hook surface, and Kiro CLI is not the
  Kiro IDE; both are recorded where their rows are.

## 1.0.11

- Every host-specific folder is now named from the general package. SKILL and REFERENCE carry a short table
  pointing at `hooks/` (Claude Code, Codex), `goose/`, `openclaw/` and `tools/ambient.mjs`, so an agent can find
  the optional extras for its own host instead of having to be told they exist. Codex's hooks were documented
  here as absent: they are not. A plugin may bundle `hooks/hooks.json`, the same file Claude reads, with
  `SessionStart` and `SessionEnd` among its events - so one file now serves both, and the pair is complete
  (ambient at the start, session filing at the end).

## 1.0.10

- The Claude Code plugin now carries a SessionStart hook: a small Node script that reads a credential
  if this machine has one and prints the shelf's context before the model answers, so a session starts
  oriented instead of asking. With no credential it prints nothing, which is the normal case on an
  OAuth-connected host, and it never exits non-zero, so a network problem can only mean a quieter session.
  Plugin hooks ship in hooks/hooks.json; the plugin version has to change for a client to re-cache them.

## 1.0.9

- The consent page now answers the question OAuth leaves open. OAuth covers the host and leaves no credential
  to copy, so after approving, the page says what covers the CLI, a hook or another machine, and links to
  where an agent credential is made.
- `centricmem oauth clients` (operator, read-only) lists the OAuth registrations and marks which callbacks
  are already allowed. "Which host still needs allowing" is now a command rather than a support email,
  and it says a guest machine is not the librarian host instead of printing an empty table.
- `npm run sync:origin` compares the API host's static pages by checksum and copies only what drifted. Its
  first run found three pages out of date; its second was a no-op. The nginx template in that folder is
  deliberately excluded, because the live snippet carries its own additions.

## 1.0.8

- The health score stops reading a review queue as sickness: same-topic decisions are still listed, but their penalty is capped, so a shelf with pairs to review reads healthy instead of zero (0220's point, now agreed by the score).
- Line endings are declared in `.gitattributes` and the file git had silently marked binary is now pure LF: a one-line edit produces a one-line diff again.
- `npm run bump -- x.y.z` performs the version map AND rebuilds before running the gates - forgetting that step is what broke the 1.0.7 test run.
- Housekeeping: the shelf's active_context was about 40 days stale and is refreshed; the origin's dist backups went from 23 to the 3 newest (32 MB to 4 MB); the two dead centricmem-pending directories and the leaked test-fixture api.json are gone.
## 1.0.7

- The public Skill is **MIT** from 1.0.7: commercial use allowed, copyright notice kept. It was PolyForm Noncommercial through 1.0.6 and that grant is not withdrawn retroactively. The CentricMem name and the hosted librarian are not part of the grant.
- Host-specific operational detail is served on request (`cm_ops`, 15.3 KB) rather than shipped in every copy; the canonical MCP object is written once instead of four times.
- New-IP notices name the calling agent (registered OAuth client first, then the writer header), and the operator log carries it too.
- A dead MCP session is named as such - probe, re-handshake, retry - instead of looking like a bad credential; unreachable memory says so and never falls back to a local hub.
- The verb gate now compares the app routes, the origin snippet and the MCP gateway table, which is how `cm_ops` was caught answering "Unknown librarian path".

## 1.0.6

- A dead MCP session is now named as such (probe, re-handshake, retry) instead of being mistaken for a bad credential, and unreachable memory has an explicit contract: say so, keep working, never fabricate.
- Host-specific install, refresh and failure detail is served on request (cm_ops) rather than shipped in the public copy. The canonical MCP object is written once instead of four times.
- The ambient refresh stops at the librarian instead of falling back to the local hub, where a stale reading could arrive labelled healthy.
- The Skill title no longer carries a version number (it had drifted three releases behind the metadata).

## 1.0.5

- guest HTTP: the shelf travels as `?library=` on reads (a guest `search -p` returned every shelf before), and a host with no credential is told so instead of being told the librarian is unreachable.
- `GET /distill`: a guest can read distill suggestions over HTTP; rewriting AGENTS.md Global Rules still needs the host.
- OAuth: a callback mismatch is now actionable and logged, loopback paths get the slack hosts need (trailing slash, one extra segment), and the consent page offers the device flow when a request is rejected.
- Redaction: the auth-scheme rule requires a 20+ character value, so it stops eating the word after "Bearer" in prose.
- Gates: `npm run check:verbs` proves every verb in VERB_ROUTES has a public nginx location (or a declared host-only reason), checked against docs/origin/; both it and the guest POST shelf contract run in `npm test`.
- `centricmem status --json` prints the guest / workspace / project status as JSON.

## 1.0.4

- **Skill 1.0.4 / CLI 1.0.4** (one number). No Skill body change: the fixes are on the CLI and the librarian, not in how an agent files. Guest HTTP now resolves the credential in the order the Skill already documents (env -> claimed `mcp.json` -> catalog/`api.json`), `-p` / `--library` actually scopes guest reads, and the credential redactor no longer eats the word after the auth scheme.
- The librarian ships the matching read path: `GET /distill`, so a guest can read the distill suggestions its ambient recommends (`centricmem promote --from-distill`) instead of being told to run a host-only command. Rewriting `AGENTS.md` still belongs to the host that owns the file.

## 1.0.3

- **Skill 1.0.3 / CLI 1.0.3** (one number). The Skill body now says what the API actually writes: `cm_import` `items=` adds cards under `imported/kept/`, while `cm_import` `bundle: {version: 1, ...}` is the full ImportBundle and also writes **library files** - `context` -> `active_context.md` (the shelf current focus), `rules` -> `AGENTS.md` Global Rules - plus `decisions` / `lessons` / `sessions` / `imported` / `research`. A credential that can open a shelf can write those; it was never host-only.
- The CLI ships the matching hardening: an unknown top-level bundle slot is a `400 BAD_IMPORT_BUNDLE` naming the slot and the allowed list, instead of being dropped silently.

## 1.0.2

- **Skill 1.0.2 / CLI 1.0.2** (one number again). No Skill body change: the CLI shipped the guest-read crash fix, a shared `fetchWithDeadline`, a clean `npm audit` and the DSH pin bump; REFERENCE.md no longer names a side-copy path nothing writes.

## 1.0.1

- **One number again: Skill 1.0.1 / CLI 1.0.1.** No Skill body change; the CLI shipped two fixes (see the CLI CHANGELOG). The Skill is renumbered because the Skill and the CLI carry one number per release.

- **One number for the Skill and the CLI.** From here on the Skill and the CLI ship the same version, and this repo is the truth source for it (`install.json` `skill`/`cli`, `package.json`, the SKILL.md frontmatter, and the plugin manifests all say `1.0.0`). This is package bookkeeping only - it is not a statement about hosted-service availability.
- Credential handling (folded in from 0.21.93): never echo a credential value. Confirm a credential with a fingerprint (`9352... len=64 fp=5E4ED29C`), never by dumping `mcp.json` / `config.toml` / `*.env` whole, and never redact by length threshold (short credentials slip through). If a credential reaches the transcript, say so in that turn and rotate it.
- New-network notice (CLI 1.0.0): a credential used from a network we have not recorded for it emails its owner once - source IP, coarse edge location from our edge provider, and the client name the caller reported, never the credential. IPv4 groups by `/24`, IPv6 by `/64`, at most 5 notices per credential per hour, and `CENTRICMEM_IP_ALERT=off` disables them. A shared shelf credential notifies the shelf owner.

## 1.0.0

## 0.21.93

- Credential handling hardened (agent side): **never echo a credential value.** Confirm a credential with a fingerprint (`9352... len=64 fp=5E4ED29C`), never by dumping `mcp.json` / `config.toml` / `*.env`, and never by redacting on a length threshold - short credentials slip through it. Adds fingerprint idioms and blast-radius + rotation steps. Librarian CLI unchanged (**0.21.80**).

## 0.21.92

- Install copy clarifies names: `centricmem` = product/CLI; `centricmem-skill` = this GitHub package; `centricmem-agent` = Agent Skill folder (`--skill` / path). Not a rename. Librarian CLI unchanged (**0.21.80**).

## 0.21.91

- Skill refresh: install morphologies (hub body / junction reuse / parallel body). Hosts outside that list must discover and remember this client�s load path and refresh only that tree � do not invent a shared hub or unify sibling copies. Librarian CLI unchanged (**0.21.80**).

## 0.21.90

- Findability: SKILL.md opens with a five-line Do not summary. After a disk refresh, re-read SKILL + Do not before the next write. �2 and Skill refresh stress load path ? refresh path; optional inventory for sibling copies; the host's install tool often fails a rename while the host is running � file-level overwrite still works, then sync plugin-packages.json. cm_search takes q (not query). Librarian CLI unchanged (**0.21.80**).

## 0.21.89

- Skill refresh: description asks agents to compare the loaded copy vs skill_latest on session start. Plugin-tree hosts prefer the host's install_source tool with the full URL https://github.com/zeyu-j/centricmem-skill (kind plugin; dry-run then apply); read version from the plugin package.json, not ~/.agents. Limits: detect, install, ask human to restart � this chat keeps the already-loaded Skill. Librarian CLI unchanged (**0.21.80**).

## 0.21.88

- Optional host hooks are documented as weakly coupled to the Skill: baseline remains Skill section 4 + cm_*. Agents without hooks still file normally. REFERENCE covers L1-L3 roles; guest leftover-hub log-session hooks stay unsupported. On a host whose Stop event is observation-only, session auto-file needs an optional script, not a Stop continue. Librarian CLI unchanged (**0.21.80**).

## 0.21.87

- MCP JSON responses include `charset=utf-8`. `cm_import` stamps `logged_by` from the request writer when `imported[].agent` is omitted; identical re-imports report `unchanged` (not `updated`). `workSiblings` is always a number (collapsed matches in this result set; not total cards for the work). Doctor shows CLI token source. Direct `/mcp` scripts **must** send a non-empty `User-Agent` (else Cloudflare 403). Librarian **>=0.21.80**.

## 0.21.86

- Import dry-run/apply share created/updated counts; same `rel_path` without `external_id` is updated; `files[]` lists actions. `imported[].agent` stamps `logged_by` (default migration). `cm_show` remaps bare `rel_path` to `imported/...`. Guest CLI `import`/`index` use librarian HTTP when a Bearer is set. Librarian **>=0.21.79**.

## 0.21.85

- MCP opts for ACP agents: prefer `cm_ambient` with `shelf=` first (`cm_health` only when tools missing / connect / ambient unhealthy). Browse lists default to 50. Librarian **>=0.21.78** (ambient Conflicts capped; short MCP `content` + full `structuredContent`; lean search rows; shorter write-tool descriptions).

## 0.21.84

- Import shapes hard-warn: top-level `items=` creates daily `imported/kept/`; upsert corpus paths need `bundle.version:1` + `imported[].rel_path`. Hosted shelf is not a local junction; import then `cm_index`. Librarian CLI unchanged (**0.21.77**).

## 0.21.83

- Bearer table: `%LOCALAPPDATA%\centricmem\centricmem.mcp.json` + redact rule; Search and show: `cm_show` + `heading=` (first match); omit `q` + `shelf=` lists cards; a plugin refresh replaces the whole package metadata. Librarian CLI unchanged (**0.21.76**).

## 0.21.82

- Skill refresh: update the copy **this host loads**. `npx skills add -g` writes `~/.agents` and does **not** update a host's own plugin tree. `cm_ambient` with `shelf=` shapes Recent/Session. Missing `charter` on a library row means unset (fall back to displayName). Librarian CLI unchanged (**0.21.76**).

## 0.21.81

- Clarify Bearer layers: docs/plans/git use `${CENTRICMEM_API_KEY}` or URL-only; `connect --claim` may write plaintext Bearer to private local MCP files; host `sends auth headers` high-risk is about apply/probe, not a ban on claim. Librarian CLI unchanged (**0.21.76**).

## 0.21.80

- Reach clarifies **remote/cloud is not paste-credential-only**: OAuth when this agent receives the browser login; Bearer only when it cannot; sandbox claim EPERM ??? human claim outside / OAuth / paste in settings. Librarian CLI unchanged (**0.21.76**).

## 0.21.79

- Extra agent credentials may be **View only** (`mode: read`): search/show/list only; writes return 403. Mint or change on Connections / `account credential --mode`. `cm_health` / `cm_ambient` surface `mode`. Default `*` and `share:` unchanged. Librarian **>=0.21.76**.

## 0.21.78

- Plugin `mcp.json` client `type` is **`http`** (Agent Plugins; wire remains streamable HTTP). Add another Agent Plugins client manifest that points at `./mcp.json`. REFERENCE: Writes table documents `supersedes` and **Edit a card** (delete + rewrite; no in-place edit). Skill refresh has a **no Node** path; connect mint failure prefers POST `/connect/device` before `doctor connect` when CLI is missing. `cm_health` `skill_install` mentions the no-Node alternative. Librarian CLI unchanged (**0.21.75**).

## 0.21.77

- Card **writing style** is the human + this agent ???????? CentricMem only requires summary + key points (structure). Different agents on the same shelf write differently on purpose. Librarian CLI unchanged (**0.21.75**).

## 0.21.76

- Per-shelf **charter** is live on the librarian: `cm_library` list/mint, `cm_ambient` `libraries` rows, Connections + Library desk. Routing #0180 matches charter (fallback displayName). Max 280 characters; empty clears. Librarian **>=0.21.75**.

## 0.21.75

- Define **chunk** (accepted unit this reply) and **yield** (any reply end). Resume after context compress / checkpoint / new chat = new session: `cm_health` ???????? `cm_ambient` first. Single-source ???4 sweep + gate (Non-Micro + zero `cm_*` + no Don't log ???????? sweep before yield). Adaptive vs wrap-up table. Slim SKILL; connect recipes stay in REFERENCE. CLI unchanged (**0.21.74**).

## 0.21.74

- Audit follow-up: browse-by-card / per-section writers, MCP 25MB keep binary, supersedes validation, drop legacy `centricmem-mcp`, MCP sessions re-check revoked credentials. Librarian **>=0.21.74**.
Skill-facing notes for [centricmem-skill](https://github.com/zeyu-j/centricmem-skill). This repo is how to use the hosted librarian.

## 0.21.73

- Shelf routing (#0180): user explicit ???????? charter/displayName match ???????? path tiebreak only ???????? mint with human-supplied name. Cite the matched line before write. Per-shelf charter shipped in Skill **0.21.76** / librarian **>=0.21.75**.

- Unknown Agent Skills hosts: copy `skills/centricmem-agent/` to `<skills-root>/centricmem-agent/SKILL.md`. After `centricmem connect --device --url-only`, finish with `connect --claim --target <that-host-config.json>` (or `CENTRICMEM_MCP_TARGETS`). Confirm with `connect --verify`. `doctor connect` prints a paste-ready block for zeyu@poppyg.com (never a credential). Repo-root `install.json` is the machine-readable recipe. Do not scrape another client's `mcp.json` for a Bearer.
- Skill frontmatter `description` is trigger-only. Wording is "this agent (and each client you install into)".

## 0.21.72

- DSH: `dsh/cordis.patch.yml` sets `failOnStartupError: true` so a missing Bearer aborts boot instead of registering 0 tools. `dsh/copy-skill.mjs` copies this Skill into `$DSH_HOME/skills/` (DSH never scans `node_modules`). Pin `github:zeyu-j/centricmem-skill#v0.21.72`. Needs `pnpm` on PATH (`npm i -g pnpm` if missing). Overlay Bearer on the same MCP `id` and restate the whole config, then a **new chat**. Tools appear as `mcp__centricmem__cm_*`. Skip `cm_keep` ???????? DSH has no plaintext transcript. Never `npx skills add -g` in DSH.

## 0.21.71

- After Approve, ChatGPT / Codex still waiting ???????? they click **Open the agent callback**. Sign-in is not the grant; they pick which existing agent credential (or mint a new extra) then Approve. Librarian **>=0.21.56**.
- ChatGPT Apps directory Skill is a Scan Tools snapshot of this folder from host MCP (`skills/list`), not a live GitHub pull. After a Skill bump: origin librarian **>=0.21.59**, then Scan Tools, then a new plugin version. Do not `npx skills add` inside ChatGPT to refresh the listed plugin.
- ChatGPT directory starter prompts (at most three, no `@mention`) are served from host MCP `prompts/list` on librarian **>=0.21.61**. If the portal Prompts tab stays empty after Scan Tools, paste those three lines; ChatGPT adds the plugin mention when it displays them.

## 0.21.70

- HTTPS OAuth callback not on the static allowlist: they request it at https://centricmem.com/oauth/callbacks (proof file or operator review). Librarian **>=0.21.55**.

## 0.21.69

- Codex / ChatGPT Mixed is not ???????OAuth plus paste a credential??????. Mixed tries unauthenticated `initialize` / `tools/list`; we 401 that. Pick OAuth for the browser, or Bearer in `http_headers` instead of OAuth.

## 0.21.68

- Every agent tries `/connect?device=` first. If minting that URL fails, they email zeyu@poppyg.com with the error (never a credential); then MCP OAuth only if this agent will receive the browser login (Grok Bot / Manus may). A Loopback `127.0.0.1` callback does not count when this agent is not listening there.
- Librarian **>=0.21.51**. CLI **>=0.21.50**.

## 0.21.67

- First connect is signup + `/connect?device=` this turn. Already added is only a Bearer or a finished OAuth login in this agent ???????? URL-only plugin / `mcp add` is first connect. Do not skip the device URL because `mcp login` exists. Loopback `127.0.0.1` does not authenticate a cloud or remote agent.
- Librarian **>=0.21.51**. CLI **>=0.21.50**.

## 0.21.66

- Codex MCP login: librarian accepts `/callback/<id>` (Codex CallbackSpecific). Approve hops through same-origin `/oauth/continue` then 302s to `127.0.0.1`. If Codex is still waiting, click **Open the agent callback**. Do not re-add the MCP URL with no Bearer.
- Librarian **>=0.21.51**. CLI **>=0.21.50**.

## 0.21.65

- Daily cards: `cm_import` `{items}` (a `bundle` that is `{items:[...]}` with no `version` is the same path). ImportBundle is `{version:1, lessons?, imported?, ???????}` ???????? junk shapes name that contract. `skipExisting` skips a dest slug instead of `slug-2.md`.
- `cm_log_decision` `refs`: `1`, `0001`, `#0001`, or a comma list. Junk is 400.
- Copy asides `imported/kept/from-*` stay out of FTS (`cm_show` by path still works). Keep stubs ?????????? on collision. `limit` caps browse and tags-only. Omit `cm_library` `id` to list shelves. `cm_index` reports `skipped`. `cm_move` `files=` is whole Markdown paths only; companion keep stubs and `- **Shelf**:` follow the card.
- Librarian **>=0.21.50**. CLI **>=0.21.50**.

## 0.21.64

- Codex still waiting after **Approve**: click **Open the agent callback** on the authorize page (the browser may block the jump to `127.0.0.1`). Do not re-add the MCP URL with no Bearer. Librarian **>=0.21.49**.
- CLI **>=0.21.48**.

## 0.21.63

- `cm_delete` `{file, shelf, heading}` removes one `##` section in `lessons.md` (notes stay sections, not one file per card). Do not pass `file#heading`. Same-title `cm_note` is an error ???????? pick a new title, or delete that heading then rewrite. Import `dryRun` `files[].file` is the disk path apply will write.
- CLI **>=0.21.48**.

## 0.21.62

- If they already added a credential or MCP URL in this agent, `cm_*` missing means a **new chat** ???????? do not mint `/connect?device=` and do not tell them to add the URL with no Bearer (that drops the credential). Ignore leftover `centricmem` on PATH when `connect --device` is missing (npm 0.14.x). First connect is unchanged.
- CLI **>=0.21.36**.

## 0.21.61

- If connect still fails after signup + `/connect?device=` / OAuth, or they have a usage problem the Skill cannot fix: tell them to email zeyu@poppyg.com (which agent + what they saw; never a credential or token). Do not send that mail for them. Website legal/privacy mail stays poppy@poppyg.com.
- CLI **>=0.21.36**.

## 0.21.60

- Hermes: `hermes skills install zeyu-j/centricmem-skill/skills/centricmem-agent`, then prefer `hermes mcp add --url https://mem.centricmem.com/mcp --auth oauth centricmem` (`auth: oauth` in `~/.hermes/config.yaml`). Bearer headers only when OAuth is unavailable. Still send `/connect?device=` unless `cm_*` work.
- Pi: `pi install https://github.com/zeyu-j/centricmem-skill` (package.json `pi.skills`). MCP is URL-only in `~/.pi/agent/mcp.json` ???????? not auto-wired.
- OpenClaw: install this repo as an Agent Plugins / Claude / Codex / Cursor **bundle**. Not ClawHub. Do not add `openclaw.plugin.json`.
- DSH: root `dsh.bundle` mounts [`dsh/cordis.patch.yml`](./dsh/cordis.patch.yml) (`@deepseek-ai/dsh-mcp-client`, URL only, MIT glue). Skill stays PolyForm. Overlay Bearer in the profile patch after `/connect?device=`. GitHub topic `dsh-plugin`.
- CLI **>=0.21.36** (guest `setup --install-skill` on CLI **>=0.21.46** also copies Claude and Pi skill homes).

## 0.21.59

- SKILL.md is the handover: When to Use plus three Typical Workflows (first connect, daily cite-and-file, empty shelf). REFERENCE holds client connect branches.
- Official 1Password Environments MCP never returns secret values. It cannot replace `/connect?device=` or OAuth, and must not reveal the agent credential into chat. The human may store the Connections backup in a vault; the agent never reads it back.
- MCP aggregators, HashiCorp Vault, and AWS Secrets Manager are the same class: a customer who already has them may inject an extra credential in their worker. They do not replace OAuth or `/connect?device=`.
- CLI **>=0.21.36**.

## 0.21.58

- Agents rename a card title with `cm_rename` `{file, shelf, title}` (optional `heading=` when the file has several `##` sections). File path stays. Decision numbers stay. Default credential or login. Extra credentials cannot. Shared shelves cannot. Humans can also rename on the Library desk.
- CLI **>=0.21.36**.

## 0.21.57

- Agents delete a single card with `cm_delete` `{file, shelf}` (library= also works). Always pass the shelf. Default credential or login. Extra credentials cannot. Shared shelves cannot. Leftover shelf delete stays `{id}`.
- After plugin install, if `cm_*` are missing the same reply must still send https://centricmem.com/login?signup=1 **and** a `/connect?device=` URL. Plugin `mcp.json` is not a completed connect. OAuth is additive.
- CLI **>=0.21.36**.

## 0.21.56

- After plugin install, if `cm_*` are missing the same reply must send https://centricmem.com/login?signup=1 **and** a `/connect?device=` URL. Plugin `mcp.json` is URL-only ???????? it is not a completed connect.
- WorkBuddy/CodeBuddy mint that connect URL this turn. Codex: `codex mcp add` then `codex mcp login` is additive; still send the connect URL unless tools already work.
- Never call librarian HTTP from the shell. Do not put `curl ` before an `https://` URL on the same SKILL.md line.
- CLI **>=0.21.36**.

## 0.21.55

- Host MCP is `https://mem.centricmem.com/mcp` only. Do not install or document a local connector.
- CLI **>=0.21.36**.

## 0.21.54

- Codex first path is `codex mcp add centricmem --url https://mem.centricmem.com/mcp` then `codex mcp login centricmem` (or the plugin `mcp.json`, same URL). Do not put a Bearer in `~/.codex/config.toml` when OAuth works.
- Do not download or hand an agent a settings file that contains a credential. A URL-only `mcp.json` or Codex toml may be copied or opened.
- Cursor may still use Add to Cursor on https://centricmem.com (URL only). Paste-credential and `/connect?device=` stay for hosts that cannot complete OAuth.
- CLI **>=0.21.36**.

## 0.21.53

- Cursor may use **Add to Cursor** on https://centricmem.com (URL only, no Bearer in the deeplink) then finish the browser prompt. Prefer `mcp.json` with `https://mem.centricmem.com/mcp` and no `Authorization`. Paste-credential and `/connect?device=` stay for hosts that cannot complete OAuth.
- Do not curl OAuth endpoints.
- CLI **>=0.21.36**.

## 0.21.52

- If this client can complete MCP OAuth, add `https://mem.centricmem.com/mcp` **with no Bearer** and finish the browser prompt. Do not curl OAuth or librarian HTTP. Hermes, Grok, and the CLI still use `/connect?device=` or paste-Bearer.
- After Skill install, the same reply must still send https://centricmem.com/login?signup=1 and tell them to save a backup of the credential ???????? Connections shows it only once; never paste it in chat.
- CLI **>=0.21.36**.

## 0.21.51

- After Skill install, the same reply must send https://centricmem.com/login?signup=1 **and** a `/connect?device=` URL, **and** tell them to save a backup of the credential ???????? Connections shows it only once; never paste it in chat.
- CLI **>=0.21.36**.

## 0.21.50

- After Skill install, the same reply must send https://centricmem.com/login?signup=1 **and** a `/connect?device=` URL. Agents with a shell (Hermes) POST `https://mem.centricmem.com/connect/device` to mint that session; keep the secret off chat; claim and write Bearer to this agent????????s MCP (`~/.hermes/config.yaml`). Signup-only stays for blocked shells (Grok). `connect --device` stays when `centricmem` is on PATH.
- CLI **>=0.21.36**.

## 0.21.49

- After Skill install, the same reply must send https://centricmem.com/login?signup=1 unless `cm_health` already works. A working terminal is not the CentricMem CLI ???????? `connect --device` only when `centricmem` is on PATH. Hermes: `~/.hermes/skills/` and Bearer in `~/.hermes/config.yaml`.
- CLI **>=0.21.36**.

## 0.21.48

- Login uniquely owns card delete, billing, rotating the default credential, and deleting the account (Billing). Never call account delete from MCP.
- Named shelves: Lite/Education 1, Pro 10, Ultra 50, Lifetime 1 20, Lifetime 2 100. Extra credentials are uncapped.
- CLI **>=0.21.36**.

## 0.21.47

- Lifetime 1 sits between Pro and Ultra (2GB / 20 named shelves). Lifetime 2 is above Ultra (20GB / 100). Not Pro/Ultra pay-once. List is about five years of yearly.
- CLI **>=0.21.36**.

## 0.21.46

- Lifetime 1 is Pro, pay once (2GB / 20 named shelves). Lifetime 2 is Ultra, pay once (20GB / 100 named shelves). List is about five years of yearly.
- CLI **>=0.21.36**.

## 0.21.45

- Every card needs a **summary** (`title`, and `cm_done` `summary=`) and **key points** in the body. Title-only / keep stub / empty headings is not a card.
- CLI **>=0.21.36**.

## 0.21.44

- A titled keep stub is not filing. Keep the original, then `cm_note` whose **body is the key points** later agents `cm_show` (writing style, SOP, literature). Attachments are not searchable; do not load them.
- CLI **>=0.21.36**.

## 0.21.43

- The agent files. One or a few originals: `cm_keep` then `cm_note`. A folder: `cm_keep` `{card:false}` then one `cm_import` `{items}`. Do not send a zip through MCP. Archive **Upload zip** only if you already packed a zip or the agent cannot read the files.
- Ignore host `cm_doctor` saying the Skill is outdated ???????? that is the librarian disk. Compare this file to `skill_latest` / GitHub.
- CLI **>=0.21.36**.

## 0.21.42

- Bulk ingest: stage cards and originals locally, then **one librarian commit**. Caps: 50 cards, 50 attachments, 32MB zip, 80MB uncompressed, 25MB per file (`cm_health` `package`). Agent: `cm_keep` `{card:false}` then one `cm_import` `{items}` with `attach` pointers. Do not send a zip through MCP. Humans upload the zip on Archive; each card names its shelf (`Shelf:` or a Tags token that is the shelf id).
- CLI **>=0.21.36**.

## 0.21.41

- `libraries=` may list `share:<accountId>:<slug>` when someone shared a named shelf with this email. Pass that id as `shelf=` exactly. Do not mint `share:`. Login and the default credential (`*`) see invited shelves; extra credentials do not. Copy onto a shelf you own; do not delete or move a shared shelf.
- Attachments and named shelves: Lifetime 1 is 2GB / 20 shelves; Lifetime 2 is 50GB / 1000. Monthly extra-shelf caps are unchanged. Extra credentials stay uncapped.

## 0.21.40

- `cm_move` `{from,to,files}` relocates selected Markdown cards onto another named shelf. Source files are deleted. Decision numbers stay if free on dest, otherwise a new seq. Attachments re-attach on dest. Default credential or owner login; extra credentials cannot. Pick cards with `cm_search` / `cm_show`. Do not download originals to ???????move?????? them. `cm_copy` still copies a whole leftover shelf; card delete stays login-only.

## 0.21.39

- Hosted ambient/doctor: unmatched cwd or omitted `shelf=` is `library=(none)` plus `libraries=` ???????? not the hub `use` pin. Pick a named shelf this turn (or mint). Extra credentials with exactly one grant still open that shelf. Guests do not `--link`.
- After first `cm_health` this chat, say **once** which credential (`*` = default / every shelf, else list extra grants). Suggest Connections grant ticks or minting an extra for another agent; authenticate default if this extra is too narrow. Never paste credentials; never change grants via MCP.
- Unmatched cwd is not a shelf. If ambient is `library=(none)`, pick from `libraries=` or mint. Do not use the hub `use` pin.

## 0.21.38

- CodeBuddy / WorkBuddy: `.codebuddy-plugin/marketplace.json` (and `.workbuddy-plugin/` alias). Add with `codebuddy plugin marketplace add zeyu-j/centricmem-skill`.
- Kimi Code: `.kimi-plugin/plugin.json` plus a Custom catalog. Install with `/plugins install https://github.com/zeyu-j/centricmem-skill`. Host MCP Bearer is `CENTRICMEM_API_KEY` (never in chat). Official/Curated listing is a Moonshot PR ???????? not a self-serve form.

## 0.21.37

- If the shell is blocked or `centricmem` is missing, do not retry CLI. Send https://centricmem.com/login?signup=1; the human adds `https://mem.centricmem.com/mcp` in this agent????????s MCP settings (credential from Connections, never in chat). `connect --device` stays the path when CLI works.
- Empty shelf: offer once to file existing durable memories as cards (capture stays; they may skip).
- Website copy prompt is one line.

## 0.21.35

- After `/connect?device=` writes cloud MCP, retry librarian tools **in this chat**. A new chat only if they still 401.

## 0.21.34

- A better shelf **label** (rebrand, leftover folder slug) is renamed this turn: default credential `cm_library` `{id, displayName}`. The id stays. Extra credentials cannot. Do not invent a prettier name. Humans can still rename on the Library desk.

## 0.21.33

- Guest `setup --install-skill` copies Skill files only (CLI >=0.21.25). It must not rewrite Host MCP from leftover catalog. If tools 401 after an older CLI did that, authenticate with a new `/connect?device=` link, then a new chat.
- One GitHub repo is the install surface for every Agent Skills / Agent Plugins client: Cursor (`.cursor-plugin/marketplace.json`), Claude Code (`.claude-plugin/marketplace.json`), Codex (`.agents/plugins/marketplace.json`), Copilot CLI, Kiro Powers (`.kiro/plugins/marketplace.json`), plus `npx skills add` for SKILL.md. Sweep, refresh, and deferred hold are agent-neutral.

## 0.21.32

- Humans rename a shelf **label** and browse every card on the Library desk. The shelf id stays (`shelf=` / folder / grants). Default credential: `cm_library` `{id, displayName}` on an existing shelf updates that label. `cm_search` without `q` and with `shelf=` lists cards (one per file).
- Marketplace packaging: SkillKit well-known at `https://centricmem.com/.well-known/skills/`; HOL Plugin Scanner CI on this repo; Agent Plugins keywords include `agent-plugins` / `agent-skills`. The Agent Plugins directory already lists `centricmem-skill`.

## 0.21.31

- Librarian down or token failed: still compose the sweep and hold it (`CentricMem deferred sweep` + transcript path). File the hold when `cm_health` succeeds. Only skip if the human said don't log or they stopped using this Skill.

## 0.21.30

- There is no Inbox. Named shelves only. Writes without `shelf=` / `library=` / a cwd-link are 400 `LIBRARY_REQUIRED`. Leftover `unclassified` on an old hub: `cm_copy` `{from:unclassified,to:<named>}` then `cm_delete`. Never copy **to** Inbox. Dropped `cm_inbox` / `cm_classify`.
- Leftover shelf removal is **delete**, not archive: `cm_copy` `{from,to}` then `cm_delete` `{id}`. There is no restore warehouse. The website Archive desk is the live card catalog. Extra credentials may copy if both grants; only default/login may delete a leftover shelf. Card delete stays login-only.

## 0.21.29

- Organize leftover named shelves **on the librarian**: dest must exist (`cm_library` if needed). `cm_copy` `{from,to}` copies cards and attach originals (identical skip; collisions `imported/kept/from-<id>/`). Then `cm_archive` `{id}`. Never download originals to this computer. Extra credentials may copy if both grants; only default/login may archive. Card delete stays login-only.

## 0.21.28

- If a credential was pasted into a chat, the owner signs in and rotates it on Connections. The old secret dies. Agents never ask for the new one in chat.

## 0.21.27

- Refresh compares `metadata.version` (not a top-level `version` credential). The installed Skill path is agent-neutral.

## 0.21.26

- Extra credentials: authenticate so the owner enters the **default** credential to mint a shelf. Connect does not create shelves. Inbox drain extras can `apply`.
- Packaging: Copilot CLI marketplace at `.github/plugin/marketplace.json`; Grok Build manifest at `.grok-plugin/plugin.json`; Codex `composerIcon` at `assets/icon.svg`. Swap that SVG (and the website favicon) when the logo changes.

## 0.21.25

- One agent-credential type. Default (`*` = every shelf) is unique and renameable; it cannot be revoked. Extra credentials grant one or more shelves and are uncapped. Login uniquely owns delete and billing. Website **Billing** shows the plan; after the first Stripe customer it opens the Customer Portal.

## 0.21.24

- MCP/HTTP accept `shelf=<id>` as an alias of `library=<id>`. Account JSON still has `libraries` and also `shelves`.

## 0.21.23

- Public names: **Library** (one per person) ???????? **Shelf** (pairing-credential vault) ???????? **Card**. Agents pass `shelf=<id>` or `library=<id>`. Default account credential = every shelf in this library. Pairing credential = that shelf. Inbox is a system shelf, never a sweep target.
- Sign up is open. Install copy no longer says invite-only.

## 0.21.22

- `SKILL.md` follows the Agent Skills specification: `name`, `description` (what + when), `license`, `compatibility`, and `metadata` (version / CLI floor / changelog).
- This repo is also an Agent Plugins 1.0 package (`plugin.json` + `skills/` + `mcp.json`) for Codex, Copilot, and Kiro. MCP is `https://mem.centricmem.com/mcp` with no token in git. Codex-native pack: `.codex-plugin/plugin.json`.
- Still one public skill: `centricmem-agent`. Install remains `npx skills add zeyu-j/centricmem-skill --skill centricmem-agent -g`.

## 0.21.21

- Authenticate is always a `/connect?device=` link. The agent runs `centricmem connect --device` and sends only that URL. You have **ten minutes** to enter the credential. Sign in at the website for the dashboard ???????? there is no ???????connect this computer?????? button. Never paste a credential into chat.

## 0.21.20

- Remote agents (VPS / Cloud Agent): the agent runs `centricmem connect --device` and sends only the printed `/connect?device=` URL. You have **ten minutes** to enter the credential on that page. The secret never appears in chat. Then start a new chat there.
- On the computer in front of you, the agent still sends `https://centricmem.com/connect` (loopback helper). Never paste a credential into chat.

## 0.21.19

- Login uniquely owns delete and billing. The **default** account credential (all libraries) may mint, rename, grant, and revoke other credentials ???????? including every pairing credential on a library. Pairing credentials cannot. New tokens stay off chat (dashboard / CLI, not MCP).
- Attachments are metered per plan (Lite 100MB, Education 200MB, Pro 1GB, Ultra 10GB). Markdown is unlimited. Over quota, keep fails ???????? the agent says so.

## 0.21.18

- The authenticate link accepts **any** agent credential: default (every library) or a pairing credential (that library). Default is one choice, not the only one.
- Not a one-click install. You enter the credential on `https://centricmem.com/connect` ???????? never in chat.

## 0.21.17

- When a credential is needed, the agent sends the authenticate link `https://centricmem.com/connect`. You enter the credential on that page ???????? never in chat. Not a one-click install. The helper on this computer (`centricmem connect`) writes MCP for every agent.
- The owner's agents use the **default account credential** (all libraries). Friend pairing credentials stay one vault.

## 0.21.16

- `/connect` is for **every** agent: copy the same host MCP snippet (never paste a token in chat). CLI `centricmem connect` writes MCP configs it finds on this computer. Optional Cursor one-click is not the product.
- The owner's agents use the **default account credential** (all libraries). Friend pairing credentials stay one vault.

## 0.21.15

- Paste an agent credential on **this computer** at `https://centricmem.com/connect` (Cursor opens an install prompt). Never paste a token in chat. CLI: `centricmem connect` writes `~/.cursor/mcp.json` from a local page.
- Owner Cursor still uses the default account credential (all libraries). Friend pairing credentials stay one vault.

## 0.21.14

- Sweep never writes Inbox (`unclassified`). Pick a named library, or mint one (`cm_library`) when none fits. Drain leftovers with classify ???????? do not leave them for the human. Pairing credentials still cannot mint a library.
- The owner's agent uses the **default account credential** (all libraries). Friend pairing credentials stay one vault.
- Still no curl. Originals and credential minting stay on the dashboard.

## 0.21.13

- One MCP Bearer can be an **account credential**: the owner grants which libraries it may open (`library=` / `cwd=`). Friend-style pairing credentials stay one library. Isolation is one credential = its grants.
- Still no curl. Originals and credential minting stay on the dashboard. Login session is not for agents.

## 0.21.12

- Agents use the hosted MCP URL `https://mem.centricmem.com/mcp` with the appropriate agent credential.
- Same `cm_*` tools. Still no curl. Originals stay on the dashboard.

## 0.21.11

- The agent talks to the librarian only through host MCP (`cm_health`, `cm_search`, `cm_keep`, ???????). It does not curl. Originals stay on the dashboard.
- After `centricmem setup --install-skill`, Cursor MCP is merged on this machine. A new chat picks up the tools.

## 0.21.10

- The hosted MCP exposes the same librarian verbs as this Skill, including import, classify, and index. Originals, delete, and account stay on the dashboard.

## 0.21.9

- The agent files when the work is real ???????? you do not have to say wrap up. Closing the tab does not file; it files before it stops.
- If this Skill is behind GitHub, the agent runs `npx skills add` once. This chat still uses the loaded copy; the next chat uses the new one.

## 0.21.8

- Hosted `/ambient` is not your Skill version. If this file is old, re-run `npx skills add zeyu-j/centricmem-skill --skill centricmem-agent -g`.
- This GitHub repo ships the Skill only (install + how to use).

## 0.21.7

- At close, the agent keeps this chat????????s transcript in object storage, then files units. You download originals from the dashboard.

## 0.21.4

- Capture stays in the agent you already use. CentricMem organises and retrieves on the hosted librarian.
