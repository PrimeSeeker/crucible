Lane: very-small (operator-confirmed 2026-12-23)

# The Antigravity CLI: a third host, and a review seat from Claude Code

## Intent

Crucible serves two hosts, Claude Code and Codex. The maintainer wants to
run it on a third, Google's Antigravity CLI (`agy`), in two uses: mostly
`agy -p` review seats that a Claude Code session starts, and now and then
a session on agy itself, for one to fix the process from inside. The goal
is mechanical support: crucible installs on agy, a session there reaches
the router and finds its host's operations named, and a controller on
Claude Code finds the command that starts a seat on agy. As a host it is
labelled unmaintained from the start, as Codex is, and every text that
states support says so. No hook is registered on agy: discovery reached
the router without one, and a hook would put the router into every
`agy -p` review seat too.

Premise, measured 2026-12-23 on agy 1.6.2, Windows 11, model Gemini Neon
(High), one `agy -p` session each, in throwaway repositories, crucible
0.39.0-rc.16 with a draft manifest and host map placed in the
repository's `.agents/plugins/`:

- **Routing.** Given a small feature request, a session with no hook and
  one whose SessionStart hook injected the router both read brainstorming
  before anything else but the router, and stopped to ask with no file
  changed. The session with no hook found the host map in the references
  folder, though the router did not name it.
- **The seat.** A session given a filled branch-reviewer card by file
  path, crucible installed, read the router, then its template, and
  returned the template's full report as its final message; it found both
  planted defects and wrote only in its scratch directory. An earlier
  session, asked to create a file outside its repository, was not refused:
  nothing but the prompt keeps a seat read-only.
- **Dispatch.** `invoke_subagent` started an agent that did not know a
  codeword its parent had been given; its result arrived as a message once
  the parent ended its turn; `send_message` reached the same agent with
  its context intact. The tool's schema, as two sessions read it out, has
  a `Model` argument, `inherit` where omitted, whose values name a model
  and its thinking level together. agy's documentation lists no such
  argument.
- **Install.** `agy plugin install` took the draft tree from a local
  directory, and another public plugin from a GitHub tag URL, of which it
  fetched that tag. Its loader skips crucible's seven Claude Code agents,
  whose model names it does not know.

Not measured: a rate for any of these; an interactive session; anything
past the design gate; compaction; a seat stopped by a usage limit; a run
whose tool call was refused, which agy's documentation says still exits 0
with a notice on stderr; parallel agents; Gemini Carbon; the desktop app
and the IDE.

No break: nothing the base does today changes for Claude Code or Codex.

## Change list

- `.antigravity-plugin/plugin.json`: agy's manifest, its version equal to
  the other three.
- `skills/using-crucible/references/antigravity.md` and
  `antigravity-dispatch.md`: the adapter pair, answering the questions the
  other two pairs answer, in their order. Model roles: default Gemini Neon
  (High), alternate Gemini Carbon (High), bounded the default's model.
- `skills/using-crucible/SKILL.md` § Runtime reference: the adapter files
  named by pattern, so the envelope stays under its limit.
- `skills/using-crucible/references/claude-code-dispatch.md`, Seat on
  another host: the agy command beside the Codex one.
- `docs/antigravity.md`: install, one router, the routing check, status,
  rollback.
- `README.md`, `AGENTS.md`, `docs/dual-runtime.md`, `docs/upstream.md`,
  `hooks/README.md`: what they say of the hosts and of the manifests that
  carry a version.
- `docs/decisions/runtime-adapters.md`,
  `docs/decisions/model-roles-and-effort.md`: the position and its basis,
  each with a `## Changes` line.
- `tests/`: the fourth manifest in the version check, its own checks, the
  new adapter pair in the router tests, Gemini model terms in the scanner
  with their allowlist rows, the prose budget.

## Acceptance

1. agy's own validator finds the plugin and its twelve skills, and its
   only errors are the seven skipped agents (one-time, since it needs agy;
   fails at `eb2d477`, no manifest):
   `agy plugin validate . --json | python -c "import sys,json; t=sys.stdin.read(); d=json.loads(t[t.index('{'):]); s=d.get('components',{}).get('skills'); e=[f for f in d.get('findings',[]) if f.get('severity')=='error' and not str(f.get('file','')).startswith('agents/')]; print(s,e); sys.exit(0 if s==12 and not e else 1)"`
2. Each model the host map's Model roles entry names is one agy lists
   (one-time; fails at `eb2d477`, no host map):
   `agy models | python -c "import sys,re; live=sys.stdin.read(); t=open('skills/using-crucible/references/antigravity.md',encoding='utf-8').read().split('## Model roles')[1]; roles=re.findall(r'^- \*\*\w+\*\* \S+ \x60([^\x60]+)\x60', t, re.M); bad=[r for r in roles if r not in live]; print(roles,'bad:',bad); sys.exit(1 if bad or len(roles)!=3 else 0)"`
3. `python -m pytest tests/` passes, with the four versions checked equal
   and the envelope under its limit.

## Out of scope

- A hook on agy, instrument agents in agy's format, and a listing in its
  marketplace.
- Any support promise for agy as a host, and measurement past the above.
- Whether Codex stays a host (`docs/backlog/codex-host-unmaintained.md`).
- When a review takes a seat on another host: still only where the
  operator asks.
