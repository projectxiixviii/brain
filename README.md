# brain

Your second brain. Dump everything into `INBOX.md`. Ask Claude to organize.

## Quick Capture

### From your computer (terminal)
```bash
# Add this alias to your .bashrc or .zshrc:
alias brain='cd ~/brain && echo -e "\n$(date +"%b %-d %I:%M%p") — $*" >> INBOX.md && git add -A && git commit -m "dump" && git push'

# Then just:
brain "idea for the app: add dark mode toggle"
brain "remember to call dentist tomorrow"
brain "that article about distributed systems was interesting"
```

### From your phone
1. Open GitHub mobile app
2. Navigate to this repo → INBOX.md
3. Tap the pencil icon to edit
4. Add your thought at the top (below the ---)
5. Commit

### Even faster on phone (iOS Shortcut)
You can create a Siri Shortcut that:
1. Asks for text input
2. Uses the GitHub API to append to INBOX.md
3. Done in one tap + voice/type

## Files

| File | Purpose | Who writes it |
|------|---------|--------------|
| `INBOX.md` | Raw brain dump. Just throw stuff here. | You |
| `HOTLIST.md` | 5-7 things that matter right now | Claude |
| `COMPILED.md` | Organized view of everything | Claude |
| `ICEBOX.md` | Someday/maybe parking lot | Claude |

## How to use with Claude

When you want things organized, just tell Claude:
- "process my brain dump"
- "what's in my brain?"
- "update my hot list"
- "compile everything"

Claude will read your repo, organize entries, and update the files.
