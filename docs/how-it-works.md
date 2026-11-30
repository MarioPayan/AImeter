# How AImeter works

The short version is in the [README](../README.md). This is everything else.

## Installing by hand

Take the binary for your machine from the
[latest release](https://github.com/MarioPayan/AImeter/releases/latest), `tar -xzf` it,
and put `aimeter` anywhere on your `PATH`:

| Platform | File |
|---|---|
| Linux, Intel/AMD | [`aimeter-x86_64-unknown-linux-gnu.tar.gz`](https://github.com/MarioPayan/AImeter/releases/latest/download/aimeter-x86_64-unknown-linux-gnu.tar.gz) |
| Linux, ARM | [`aimeter-aarch64-unknown-linux-gnu.tar.gz`](https://github.com/MarioPayan/AImeter/releases/latest/download/aimeter-aarch64-unknown-linux-gnu.tar.gz) |
| macOS, Apple silicon | [`aimeter-aarch64-apple-darwin.tar.gz`](https://github.com/MarioPayan/AImeter/releases/latest/download/aimeter-aarch64-apple-darwin.tar.gz) |
| macOS, Intel | [`aimeter-x86_64-apple-darwin.tar.gz`](https://github.com/MarioPayan/AImeter/releases/latest/download/aimeter-x86_64-apple-darwin.tar.gz) |
| Windows | [`aimeter-x86_64-pc-windows-msvc.tar.gz`](https://github.com/MarioPayan/AImeter/releases/latest/download/aimeter-x86_64-pc-windows-msvc.tar.gz) |

Every tarball has a `.sha256` beside it, and `install.sh` refuses to unpack a download
that does not match it.

Anywhere else — BSD, anything without a prebuilt binary:

```bash
cargo install --git https://github.com/MarioPayan/AImeter
```

That builds whatever is on `main`; the crate is not on crates.io.

Then point a statusline script at it. `exec` matters: it passes stdin through, and that
payload is where the model, the reasoning effort and the context window come from.

```bash
# ~/.claude/statusline.sh
exec aimeter line
```

```json
// ~/.claude/settings.json
"statusLine": { "type": "command", "command": "bash ~/.claude/statusline.sh" }
```

Already have a statusline script? Append to it instead — but check whether something
earlier in it consumes stdin, because that costs the whole left half of the segment:

```bash
printf '  %s' "$(aimeter line)"
```

### What the installer does, if you would rather it did it

`install.sh` is the same steps, and it is careful with the files it touches:
`AIMETER_DEST` chooses where the binary goes (default `~/.local/bin`); an existing
statusline script is copied to `statusline.sh.before-aimeter` before a line is appended;
`statusLine` in `settings.json` is only ever set when it is not already set, and every
other key is preserved; a second run changes nothing; and `--no-wire` installs the binary
alone and prints the snippet.

### Windows

```powershell
irm https://raw.githubusercontent.com/MarioPayan/AImeter/main/install.ps1 | iex
```

Same rules, and one difference: there is no wrapper script. `statusLine` points straight
at the binary, quoted so a path with a space in it survives the shell that runs it —

```json
// %USERPROFILE%\.claude\settings.json
"statusLine": { "type": "command", "command": "\"C:\\Users\\you\\.local\\bin\\aimeter.exe\" line" }
```

`%USERPROFILE%` is home, and it is asked for before `HOME`: a shell like Git Bash can set
`HOME` somewhere else, and reading a different `.claude` than Claude Code's own would be a
worse failure than printing nothing. The cache goes in `%LOCALAPPDATA%\aimeter`.
`-NoWire` is the switch that prints the snippet instead of writing it — piping into `iex`
cannot pass arguments, so that one needs the file saved first. WSL is Linux as far as any
of this is concerned; use `install.sh` there.

## Where the numbers come from

| Source | Gives | Needs |
|---|---|---|
| the statusline payload on stdin | model, reasoning effort, context window, `W` | nothing |
| `GET /api/oauth/usage` | every window, including the model-scoped one | your OAuth token |
| `~/.claude.json` → `cachedUsageUtilization` | the same object, as of whenever Claude Code last refreshed it — older versions only; 2.1.316 no longer writes it | nothing |

Claude Code pipes a statusline command about fifteen fields on every render; four are
read. `context_window.used_percentage` and `effort.level` are free — no credentials, no
network — and they are the only two that describe a ceiling you are moving toward or the
reason you are moving toward it quickly. Cost is not read: on a Max subscription
`total_cost_usd` is `0`, and percent-of-limit is the real currency.

Ranking is by recency, so nothing needs a flag to say which source is in play. stdin wins
on the numbers it carries because it is regenerated every render. The model-scoped window
exists only in the other two.

### Codex, if it is installed

Most people who install this have no Codex, and for them nothing here exists. Whether
there is a `~/.codex` (or `$CODEX_HOME`) directory is asked first, and a no costs one
`stat`: no log is looked for, no token is read, no request is made, and no `cx` is ever
printed — the segment is byte-for-byte the one it was before Codex support. The same is
true of a Codex that is installed but has nothing to report: signed in with an API key,
which has no plan to meter, or never yet run.

With that directory on the machine, a second group follows Claude's windows behind a
`cx`. It has the same two kinds of source, ranked the same way:

| Source | Gives | Needs |
|---|---|---|
| `GET chatgpt.com/backend-api/wham/usage` | Codex's windows, now | the token in `~/.codex/auth.json` |
| the newest `~/.codex/sessions/…/rollout-*.jsonl` | the same windows, as of your last Codex turn | nothing |

Codex appends a `token_count` event carrying its limits after every model response, so
the log needs no credentials and no network — and is exactly as current as the last time
you used Codex, which for an occasional user means days. The endpoint is the one Codex's
own `/status` reads, and it is what keeps the number current while Codex is closed.

Only the last 64 KB of the log is read, and only when our endpoint copy is older than
the refresh interval: single lines of 2 MB have been seen in those files, and a render
has two milliseconds. The log is chosen by name — the path is zero-padded dates and a
timestamp — so finding it costs three directory listings and no `stat`.

Both sources describe a window by its length, and that is what picks the label: five
hours is `S`, seven days is `W`, anything else is printed as sent (`3d`, `12h`). The
slot is not used — `primary` has been observed holding the weekly window with
`secondary` empty. Codex sends no severity, so the 50/90 fallback applies.

### The token

> **The usage endpoint is undocumented, and reaching it means reading your token.**
> `aimeter fetch` reads the access token from `~/.claude/.credentials.json` and sends it
> as a bearer token to an endpoint Anthropic publishes for its own client, not for third
> parties. It works today and may stop without notice.
>
> The token is **read, never written.** AImeter does not refresh it, does not touch the
> credentials file, never logs it, and never stores it. On a 401 it falls back to the
> cache and lets Claude Code sort its own token out — refreshing it here could invalidate
> the one your editor is using. Only the `limits[]` array from the response is written to
> disk; the response also carries a `spend` object, which is dropped.
>
> **`AIMETER_NO_FETCH=1` turns it off entirely.** stdin still covers `W`. The
> model-scoped limit then depends on Claude Code's cache, which recent versions (2.1.316
> on) no longer write, so with them it is simply not shown. A long `AIMETER_REFRESH_SECS` is *not* an off switch — with nothing cached,
> the first run fetches regardless.
>
> **With Codex installed, the same goes for its token.** `aimeter fetch` reads the access
> token in `~/.codex/auth.json` and sends it, with the account id beside it, to
> `chatgpt.com` — an endpoint OpenAI publishes for Codex, not for third parties. Read,
> never written: OpenAI rotates refresh tokens, so refreshing it here would log Codex
> out. The token lasts ten days; leave Codex closed longer than that and the endpoint
> answers 401, the session log is all there is, and a rejected token is not presented
> again until Codex rewrites the file. The response names your account — email, ids,
> credits — and only the two rate-limit windows are written to disk.
> `AIMETER_NO_FETCH=1` stops this read too, and `AIMETER_NO_CODEX=1` removes Codex from
> the segment altogether.

### Why the endpoint exists here at all

`~/.claude.json` is a cache, and it is refreshed on Claude Code's own slow schedule.
`fetchedAtMs` sat unchanged through thirty minutes of continuous API traffic, and was
once observed **15.5 hours stale** — reporting 78% for a weekly window that had reset six
hours earlier, while the true figure was 0%. That is the failure the endpoint fixes, and
why every number here carries its own age.

Only `utilization.limits[]` is parsed, never its siblings. `five_hour`, `nimbus_quill`,
`iguana_necktie` and friends are internal codenames that churn; the array is
self-describing and carries its own severity.

## Things it will not do

**Show a number it cannot stand behind.** A window that has already reset shows `—`
rather than its last reading, because that reading describes a counter which has gone
back to zero. A window reporting no reset time gets no clock — the two weekly windows do
reset together to the millisecond, so borrowing one for the other would almost certainly
be right, and almost is not a claim the API made.

**Keep a dead group on the line.** Claude's `—` sits beside a tool that is running and
about to report something newer. Codex may not be opened again for a fortnight, so a
Codex window that has reset is dropped instead, and when none is left the `cx` goes with
it — the segment is then byte-for-byte what it is without Codex. A reading that is old
but whose window is still open stays, grey, and earns the `?`.

**Vouch for a number it did not get.** Staleness is tracked per limit, not per segment.
stdin covers `W` and nothing else, so when a fresh payload arrives beside a
six-hour-old cache, the model-scoped number stays grey and keeps the `?`.

**Invent a severity.** Wherever the response carries a `severity` field it is used as
sent — Anthropic knows when 78% is a warning better than a threshold invented here. Only
the context window and stdin's rate limits arrive without one; those fall back to 0–49
normal, 50–89 warning, 90 and up critical.

**Fail loudly.** Missing file, moved schema, unreadable JSON: print nothing, exit 0. A
statusline that reports its own errors corrupts the console it is drawn in. Every field
is `#[serde(default)]`, so a schema that moves costs one limit rather than the segment.

**Block.** The network refresh runs in a detached child, so a render never waits on a TLS
handshake — it prints what is already on disk and the child improves what the next render
prints. stdin is read only when it is a pipe, and with a deadline, so running
`aimeter line` by hand cannot hang.

## Labels

`W` is the 7-day window across all models, and `@` plus a model's initial is the 7-day
window scoped to that model. Claude no longer has a 5-hour session window; if the API
ever reports one again it prints as `S`. The `@` is what distinguishes the scoped window
— not the letter — so a Sonnet-scoped `@S` can never be read as a session `S`.

`cx` opens the Codex group, and everything after it is Codex's: `cx S/12% ↺2h04  W/33% ↺6d`.
Codex still has a 5-hour window, which prints as `S`; `W` is its 7-day one, and the tag
says whose they are. It is grey for the same reason the slash is: whose window it is is not a severity.

Reasoning effort is one letter: `L` `M` `H` `X`, and `MAX` spelled out because `medium`
already took `M`. A level it does not recognise prints nothing; a wrong letter is worse
than none.

`U` is mapped for `ultracode` and never prints: Claude Code resolves that rung to `xhigh`
before it builds the statusline payload, so an ultracode session shows `X`, which is the
effort it actually asks for. The mark is there for the day the payload names it.

## Environment

| Variable | Effect |
|---|---|
| `AIMETER_ASCII` | `1` forces plain-ASCII glyphs (`* \| ~ ^ .`), `0` forbids the fallback; unset, a non-UTF-8 locale switches it on automatically |
| `AIMETER_NO_CODEX` | leave Codex out of the segment: no log read, no token read, no `cx` |
| `AIMETER_NO_FETCH` | never read a token — Claude Code's or Codex's — and make no network call at all |
| `AIMETER_NO_UPDATE_CHECK` | never ask GitHub whether there is a newer release |
| `AIMETER_REFRESH_SECS` | how stale the limits may get before a background refresh (60) |
| `NO_COLOR` | print the segment without escape codes |

A trailing `↑` means a newer release exists. The check runs at most once a day, needs
no credentials, and the arrow is an [OSC 8](https://en.wikipedia.org/wiki/ANSI_escape_code#OSC)
hyperlink to the releases page — Cmd-click on macOS, Ctrl-click elsewhere. Terminals
without hyperlink support simply show the arrow, which is why it has to mean something
on its own. Terminal.app is one of those; Windows Terminal may need `FORCE_HYPERLINK=1`
set before launching Claude Code.

Whether `◈ ↺ ▁` render at all is a property of the viewer's font, and nothing on the
far side of a pipe can ask a font what it covers — the cursor-probing trick needs to own
the terminal, which a statusline child must never do to the console it serves. What *is*
detectable is a non-UTF-8 locale, where the glyphs are guaranteed to mangle: there the
segment switches to ASCII by itself (`* Opus 5.X . 37% | W/41% ~3d ... ^`), and
`AIMETER_ASCII=1` forces the same for UTF-8 terminals whose font lies.

`aimeter line --bar` adds a fill block beside each percentage. Off by default: the digits
already say what the block would, and only the digits are precise.

## Not a plugin

Claude Code plugins can declare skills, agents, hooks, MCP and LSP servers and monitors.
The main `statusLine` is not on that list, and Claude Code runs exactly one of them — so
this is a binary you compose into your own statusline script, not something you install
into the plugin system. `install.sh` does that composing for you.

## Not here on purpose

- **Cost in dollars.** Zero on a Max subscription, and marginal cost is zero besides.
- **A daemon, a watcher, a database.** One process, gone two milliseconds later.
- **Token history.** AImeter tallied every transcript under `~/.claude/projects` into a
  rollup for a while, to drive a TUI. The TUI went and the tally went with it rather than
  living on as a second product inside a repo that does one thing. Both are in the git
  history, along with the four rules that made the tally agree with Claude Code's own
  numbers to the token.
- **Refreshing the OAuth token.** Reading it is already the compromise; writing it would
  be a second one, and one that could break your editor.

## Working on it

Rust is pinned in `.tool-versions`. CI runs these on Linux, macOS and Windows, plus
`shellcheck` on `install.sh`, a parser check on `install.ps1`, and a regeneration of the
README images that fails if they have drifted. A tagged release additionally installs
itself from the assets it just published, on all three platforms.

```bash
cargo build --release && cargo test
cargo clippy --all-targets -- -D warnings && cargo fmt --check
```

### Layout

```
src/                     the binary, about fifteen hundred lines
  main.rs                two commands, and the help text
  line.rs                renders the segment — every layout decision lives here
  limits.rs              parses whatever the API or the cache hands over
  fetch.rs               the usage endpoint, the update check, the data directory
  codex.rs               the same three jobs for Codex: its endpoint, its log, its shapes
install.sh               downloads a binary, verifies its checksum, wires the statusline
install.ps1              the same, for Windows, where statusLine points at the exe
tools/                   generate the two README images; not part of the build
docs/
  how-it-works.md        this file
  images/                segment.svg and console.svg, both generated
CLAUDE.md                install steps for agents, and the traps in this repo
.github/workflows/       ci.yml on every push, release.yml on a v* tag
```

### Two things to know before you change the segment

**The images are generated.** Run `python3 tools/segment-svg.py` and
`python3 tools/console-svg.py` after changing the segment's shape or palette, or the
README starts describing a segment the binary no longer prints. CI reruns both and
diffs `docs/images`, so a forgotten regeneration fails the build rather than shipping.

**The tests pin the clock.** The segment prints live countdowns, so `render_at` takes a
`now` and every test passes the same `NOW` constant. Asserting against the real clock
races the minute boundary and fails a few times an hour.
