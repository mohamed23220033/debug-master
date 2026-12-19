<div align="center">

# 🔬 Debug Master

**An AI agent skill that finds the real cause of bugs and fixes it — with evidence, not guesses.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Stars](https://img.shields.io/github/stars/mohamed23220033/debug-master?style=social)](https://github.com/mohamed23220033/debug-master/stargazers)

</div>

> Most AI coding tools guess at fixes and hope something sticks. **Debug Master** runs a real scientific debugging loop — reproduce, isolate, prove the cause, fix it once — and writes the regression test so the bug never comes back.

## ✨ Why Debug Master?

- 🔬 **Evidence over guesses** — no speculative "try this" edits; every fix is backed by a reproduction and proof
- 🔁 **The scientific loop** — reproduce → read the error → gather evidence → isolate → hypothesize → test → fix the root cause → verify
- 🧩 **Bug-class checklist** — off-by-one, null values, truthiness traps, shared state, async races, swallowed errors, caching, config, data contracts, and more
- 🛡️ **No band-aids** — never hides bugs with `except: pass`, `sleep`, blind retries, skipped tests, or loosened assertions
- 🧪 **Prevention built in** — adds a regression test that fails before the fix and passes after it
- 🌍 **Language-agnostic** — works with any stack: Python, JavaScript/TypeScript, Java, Go, C/C++, SQL, and more

## 🚀 Quick start

### 1. Install

Copy the `debug-master` skill folder into your coding assistant's skills
directory — the folder where your assistant loads `SKILL.md` skills from:

```bash
# Option A: use Debug Master in one project
cp -r debug-master/skills/debug-master your-project/<your-assistant-skills-dir>/debug-master

# Option B: use it everywhere (global)
cp -r skills/debug-master <your-global-skills-dir>/debug-master
```

> Replace `<your-assistant-skills-dir>` / `<your-global-skills-dir>` with the
> skills path your assistant uses. Restart or reload your assistant if it
> doesn't pick up new skills immediately.

### 2. Use it

Just ask, or invoke it explicitly:

```text
@debug-master my tests pass locally but fail on CI — find out why
@debug-master this function throws IndexError, fix it
@debug-master explain this traceback to me
@debug-master the app randomly freezes under load — track down the cause
@debug-master why does this regex return None?
```

## 🧭 How it works

| Step | What happens |
| --- | --- |
| **1. Reproduce** | Get a minimal, reliable reproduction and the full error |
| **2. Read the error** | Read the whole stack trace and the failing code — no guessing |
| **3. Gather evidence** | Actual values, recent changes (`git diff`), config, and dependency versions |
| **4. Isolate** | Binary-search the input, code path, and commits to shrink the search space |
| **5. Hypothesize & test** | One falsifiable hypothesis at a time — change one thing, re-test |
| **6. Fix the root cause** | Smallest correct fix; no band-aids, no unrelated rewrites |
| **7. Verify** | Reproduction passes, tests pass, edge cases checked |
| **8. Prevent** | Regression test + the lesson, so the bug stays gone |

### Most wanted bug classes it checks

1. 🧱 **Boundaries** — off-by-one, empty, zero, max, first/last item
2. 🕳️ **Missing values** — `None`/`null`/`undefined`, missing keys
3. 🎭 **Truthiness traps** — valid `0`/`""`/`[]` treated as missing, `==` vs `===`
4. 🔀 **Shared state** — mutable defaults, globals, aliasing, references vs copies
5. ⏱️ **Async & concurrency** — missing `await`, races, deadlocks, ordering
6. 🔇 **Swallowed errors** — bare `except`, wrong error types, lost context
7. 🗃️ **Caching & builds** — stale cache, wrong keys, old build artifacts
8. 🌐 **Environment & data** — versions, env vars, timezones, encoding, API contracts

## 📖 Example

**Bug report:** "Every new playlist starts with songs from the previous one."

**Before** — symptom patched, cause still there:

```python
def add_song(song, playlist=[]):        # ❌ default list is created ONCE
    playlist.append(song)
    return playlist
```

**After** — root cause fixed:

```python
def add_song(song: str, playlist: list[str] | None = None) -> list[str]:
    """Return *playlist* with *song* added (new list per call when omitted)."""
    if playlist is None:                # ✅ fresh list on every call
        playlist = []
    playlist.append(song)
    return playlist
```

*Root cause:* default arguments are evaluated once at function definition, so
every call that omits `playlist` shares the same list. Clearing it at the top
would only move the bug. See [`examples/before-after.md`](examples/before-after.md)
for more bug → root cause → fix stories.

## 📁 Repo structure

```text
debug-master/
├── skills/debug-master/
│   └── SKILL.md          # The skill itself
├── examples/
│   └── before-after.md   # Real bug → root cause → fix examples
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## 🤝 Contributing

Issues and PRs are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).
Good first contributions: a new bug → root cause → fix example, a new suspect
in the bug-class checklist, or a clearer explanation in the skill.

## 📄 License

MIT — free for personal and commercial use. See [LICENSE](LICENSE).

## ⭐ Star this repo

If Debug Master helps you squash a bug faster, please **⭐ star the repo** —
it helps other developers discover it. Thank you!
