# Before / After examples

Real bugs Debug Master has a nose for — the symptom, the root cause, and the
fix that actually removes it.

Each story follows the same shape:
**bug report → root cause (evidence) → fix → why it works.**

## 1. Mutable default argument shares state across calls (Python)

**Bug report:** "Every new playlist starts with songs from the previous one."

**Before**

```python
def add_song(song, playlist=[]):        # default list is created ONCE
    playlist.append(song)
    return playlist
```

**Root cause:** default arguments are evaluated once, at function definition.
Every call that omits `playlist` appends to the same list object.
(Evidence: `id(playlist)` is identical across calls.)

**After**

```python
def add_song(song: str, playlist: list[str] | None = None) -> list[str]:
    if playlist is None:
        playlist = []
    playlist.append(song)
    return playlist
```

**Why:** `None` is a sentinel meaning "not provided"; a fresh list is
created per call while callers can still pass their own list.

## 2. Truthiness check swallows a valid `0` (Python / JavaScript)

**Bug report:** "Setting retries to 0 is ignored — it keeps retrying 3 times."

**Before**

```python
retries = config.get("retries") or 3    # ❌ 0 is falsy → replaced by 3
```

**Root cause:** `or` treats `0`, `""`, `[]`, and `False` as missing, so a
deliberately configured `0` falls back to the default.

**After**

```python
retries = config.get("retries")
if retries is None:
    retries = 3
```

**Why:** check for *missing* explicitly (`is None`), not for falsiness.
JavaScript has the same trap: use `??` (nullish coalescing) instead of `||`.

## 3. A missing `await` runs code against a Promise (JavaScript)

**Bug report:** "`user.name` is always `undefined` in the API response."

**Before**

```javascript
app.get("/user/:id", async (req, res) => {
  const user = fetchUser(req.params.id);   // ❌ missing await
  res.json({ name: user.name });           // user is a Promise, not a user
});
```

**Root cause:** `fetchUser` is `async`, so it returns a Promise. Without
`await`, `user.name` reads a property off the Promise object and gets `undefined`.

**After**

```javascript
app.get("/user/:id", async (req, res) => {
  try {
    const user = await fetchUser(req.params.id);
    if (!user) return res.status(404).json({ error: "user not found" });
    res.json({ name: user.name });
  } catch (err) {
    console.error("fetchUser failed", err);
    res.status(500).json({ error: "internal server error" });
  }
});
```

**Why:** `await` resolves the Promise before it is used; the `try/catch`
and 404 turn silent failures into real responses.

## 4. A bare `except` hides the real bug (Python)

**Bug report:** "The timeout setting is silently ignored — no error, no log."

**Before**

```python
try:
    timeout = settings["timeout"]
except:                 # ❌ catches KeyError, TypeError, AttributeError... everything
    timeout = 30
```

**Root cause:** `except:` also catches a `TypeError` from, say, `settings`
being the wrong type — and quietly replaces it with 30.

**After**

```python
timeout = settings.get("timeout", 30)
```

**Why:** `dict.get` states the intent ("default when the key is missing")
and lets every other error surface loudly instead of being hidden.

## 5. Off-by-one skips the first item (Python)

**Bug report:** "The summary ignores the first transaction in every batch."

**Before**

```python
for i in range(1, len(transactions)):   # ❌ starts at 1, skips index 0
    process(transactions[i])
```

**Root cause:** `range(1, n)` starts at index 1, so `transactions[0]` is
never processed — a classic 1-based thinking slip.

**After**

```python
for tx in transactions:
    process(tx)
```

**Why:** iterate the values directly — no index, no off-by-one. If the
index is needed, use `enumerate(transactions)`.

---

Want to add an example? See [CONTRIBUTING.md](../CONTRIBUTING.md).
