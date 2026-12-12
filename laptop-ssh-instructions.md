# Send files from the laptop to the desktop

Nothing to install and nothing to set up. You only need the **passphrase**.
Both computers must be on the same Wi-Fi.

---

## Steps

**1. Open PowerShell.** Click Start, type `PowerShell`, press Enter.

**2. Go to the folder with your files.** For example:

```
cd $HOME\Documents
```

**3. Send the files.** Type this, using your own file names:

```
curl.exe -k -u drop -F "f=@report.md" -F "f=@notes.md" -F "f=@summary.md" https://10.0.0.7:8765/
```

- Type `curl.exe` exactly (with the `.exe`).
- One `-F "f=@filename"` per file. Use one, two, three or more.

**4. Type the passphrase** when it asks for a password, then press Enter.
Nothing shows on screen while you type. That's normal.

**5. Done.** You'll see something like `Saved 3 file(s): report.md, notes.md, summary.md`.

---

## If it doesn't work

| What you see | What to do |
|---|---|
| `Wrong passphrase.` | Run the command again and retype the passphrase carefully. |
| `Too many wrong passphrases` | Wait 5 minutes, then try again. |
| `Failed to connect` or it hangs | Make sure both computers are on the same Wi-Fi and the desktop is on. |
| `Failed to open/read local data` | The file name is wrong, or you're in the wrong folder. Check with `dir`. |
| A red error mentioning `Invoke-WebRequest` | You typed `curl` instead of `curl.exe`. |
