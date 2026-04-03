# brain

Second brain system. Dump raw thoughts into `INBOX.md` via the web interface. Ask Claude to organize on demand.

## Usage

### Web interface (primary)
Open `index.html` locally or visit the GitHub Pages URL. Type a thought, hit **dump it** (or `Ctrl+Enter` / `Cmd+Enter`). It auto-timestamps and syncs to this repo.

### From your phone
Same URL on mobile — it's responsive. Or use the GitHub mobile app to edit `INBOX.md` directly.

### From terminal
```bash
cd C:\claude\brain
echo. >> INBOX.md && echo %date% — your thought here >> INBOX.md
git add -A && git commit -m "dump" && git push
```

## Files

| File | Purpose | Who writes it |
|------|---------|--------------|
| `INBOX.md` | Raw brain dump — just throw stuff here | You |
| `HOTLIST.md` | 5-7 things that matter right now | Claude |
| `COMPILED.md` | Organized view of everything by theme | Claude |
| `ICEBOX.md` | Someday/maybe parking lot | Claude |
| `index.html` | Web capture interface | — |

## Processing with Claude

Open Cowork, share the `C:\claude\brain` folder, and say any of:

- "process my brain dump"
- "what's in my brain about [topic]?"
- "update my hot list"
- "compile everything"

Claude reads `INBOX.md`, categorizes entries, updates `HOTLIST.md`, `COMPILED.md`, and `ICEBOX.md`.
