# pergula — project context

A local, dependency-free web reader for Claude Code transcripts. One executable
Python file, standard library only, bound to `127.0.0.1`.

## The trap: there are two copies

The login agent runs **`~/.local/bin/pergula`**, not this source. Editing the
source changes nothing you can see until you deploy.

```sh
make status    # says whether the installed copy is current or STALE
make deploy    # tests, lints, copies, restarts the agent, waits for the port
```

Never `cp` by hand — `make deploy` runs the checks first, and the agent needs a
`launchctl kickstart` to pick the new file up (`systemctl --user restart` on
Linux).

## Layout

| Path | What it is |
| --- | --- |
| `pergula` | The entire product. Python, HTML, CSS and JS in one file |
| `test_pergula.py` | Standard-library tests. `make test` |
| `brand/` | The identity and the reasoning behind it. Start at `brand/concept.md` |
| `brand/marks/` | Every mark explored across four rounds, with the verdict on each |
| `docs/` | README screenshots. Recapture by hand; nothing generates them |

## Conventions

These are house rules from `battoni.dev/pendulum`, in
`.claude/rules/celer-03-vue-script.md` and `shared-conventions.md`. They apply to
the Python, the JavaScript and the brand scripts alike.

**No `else`.** Early returns, early assigns, or separate `if`s. In a loop, an
early `continue`. This bans `else` branches and wrap-the-whole-body `if` — it
does **not** ban the ternary operator, which may stay for a short terminal
expression.

**Early returns, not wrappers.** `if (!data) return;` then the body, rather than
wrapping the body in `if (data) { ... }`.

**Two or more operands go into a named const.** `const hasModifier = event.metaKey
|| event.ctrlKey; if (!hasModifier) return;` — never the raw condition inline.

**Blank line between distinct instructions.**

**Hygiene.** No `console.*`, no commented-out code, no TODO without a ticket, no
unused anything.

`test_pergula.py` enforces the first and the hygiene ones mechanically, so they
cannot rot.

## Things that are true and easy to break

**The page makes no network request of any kind.** No fonts, no CDN, no
analytics. The Claude mark is drawn in JavaScript rather than fetched; the
favicon and the app icon are inlined as data URIs and base64. Anything that adds
a request breaks the product's central claim.

**The interface ships in English and Portuguese.** Every string lives in
`STRINGS` near the top of the page script. A key added to one language and not
the other renders as its own name — the tests catch it.

**Colour lives in the CSS.** The `:root` block in `pergula` is the source of
truth; `brand/tokens.md` is a readable summary of it. If they disagree, the CSS
wins and the document is stale.

**The mark appears in three places at once** — the sidebar lockup, the tab
favicon and the header at 20px — plus the served `/icon.png`. All four come from
`brand/pergula-icon.svg`; regenerate with `make brand` rather than editing any of
them by hand.

**The snippet library is files, not a database.** One Markdown file per snippet
under `~/.claude/pergula-snippets/`, one folder deep for grouping. The first line
is a `# heading` that titles it and is stripped before the body reaches the
clipboard. `snippet_slug` is what keeps a title from writing outside that
directory — it is a security boundary, not a tidiness helper, and the tests treat
it as one.

The five favourites are the one thing about a snippet that is **not** in its
file: `~/.claude/pergula-favourites.json` holds slugs, so anything that changes a
slug has to move the star with it. `write_snippet` and `erase_snippet` already
do; a third way to move a file would need the same.

**The caffeinate is a child process, not a file.** The button in the sidebar
footer runs `caffeinate -disu -t`, or `systemd-inhibit` on Linux
(`caffeine_command`); `~/.claude/pergula-caffeine.json` is only a
mirror, so a restart can find the orphan it left behind. `make deploy` kickstarts
the agent and launchd takes the child with it, so `adopt_caffeine` kills whatever
the file names — after checking with `ps` that the pid is still one of `CAFFEINE_TOOLS`,
because a pid gets reused. The `-i` is the flag that matters: without it the Mac
sleeps anyway and the agents stop with it.

`claude_caffeines` is the other half: every `caffeinate` with a `claude` among
its ancestors, listed for the button and never signalled. Claude Code's own
`caffeinate -i -t 300` hangs straight off `claude`; one a session ran sits under
a shell. That parent is the whole test, so keep it if you change the walk.

**The machine tab reads private kernel fields.** `ProcessUsage` mirrors `struct
rusage_info_v6`; the kernel writes all of it, so a field dropped from the list is
memory overwritten, not a missing figure. Any reading may be None and the page
leaves it out. Off macOS `KERNEL` is None; `measurable` is what says there are readings. `core_ticks`
must hand its page back with `vm_deallocate`, or the agent grows all day.

**On Linux the same readings come from `/proc`**, in the section after it, and
`on_linux` picks at the top of each one. Two things carry the stop button's
safety there: `start` is 0 for another user's process, and `linux_services`
lists every supervised pid, with an empty name when it is the system's own, so
`can_stop` refuses it even when no row is named after it. CI runs on Linux and
reads the real `/proc`; the tests in `MachineOnLinux` use a made-up one.

Who owns a process is `owner_of`, and the start time next to each remembered pid
is what tells a survivor from a stranger that got the same number. `make serve`
runs a second sampler over the same history file as the agent, so the last one
to save wins.

**`can_stop` is a security boundary.** The page names a pid and its start time;
`stop_processes` decides again on a fresh table, and the tests treat it as one.
Homebrew services go through `launchctl bootout`, never a signal: with
`KeepAlive` they come back. Every request passes `asked_by_name`, against DNS
rebinding, and every POST `from_this_page` as well, so a new write route is
covered by being in the `routes` table.

**Transcripts only ever grow.** `parse_transcript` relies on that to parse
incrementally from a saved byte offset. The offset bookkeeping fails silently, so
change it only with the tests in front of you.

## Working on the brand

`brand/concept.md` is the source of truth for the ideas; `brand/BRAND.md` for the
mark's geometry; `brand/BRAND-DIRECTION.md` for why every decision went the way
it did, including the two attempts that were abandoned.

The short version of that history: a brand survey produces **adjectives**, and a
mark needs a **noun**. Twenty-six marks were drawn from geometry and all were
rejected; the one that survived was born from a named idea.

<!-- claude-reflect: learned rules (saved from the band; edit freely) -->
## Learned rules
- When opening a PR in this repo, update the README so users learn about the new feature.
<!-- end claude-reflect -->
