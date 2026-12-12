# Send files from the laptop to the desktop

Everything here is typed by hand on the laptop. Nothing gets installed and no
files are sent to the laptop. The SSH tools are already built into Windows.

Both computers must be on the same Wi-Fi.

---

## One-time setup (do this once)

**1. Open PowerShell** on the laptop: Start menu, type `PowerShell`, press Enter.

**2. Make a key.** Type:

```
ssh-keygen -t ed25519
```

- When it asks where to save, **just press Enter**.
- When it asks for a passphrase, type your **15-character passphrase**, then
  press Enter. Nothing shows on the screen while you type. That's normal.
- Type the same passphrase again and press Enter.

**3. Show the public key.** Type:

```
type $HOME\.ssh\id_ed25519.pub
```

It prints one long line starting with `ssh-ed25519 AAAA...`.

**4. Get that line to the desktop** (USB stick, photo of the screen, or type it
out). The desktop has to add it before the laptop can connect. This line is
safe to share. It is **not** your passphrase.

---

## Sending files (every time)

**1. Open PowerShell** and go to the folder with your files, for example:

```
cd $HOME\Documents
```

**2. Send them:**

```
scp report.md notes.md summary.md "Griffin Imlay@10.0.0.7:AgentInbox/"
```

Replace the file names with your own. You can send one file or several.

**3. The first time only,** it asks `Are you sure you want to continue
connecting?`. Type `yes` and press Enter.

**4. Type your passphrase** when asked, then press Enter.

The files show up on the desktop in `C:\Users\Griffin Imlay\AgentInbox`.

---

## If it doesn't work

| What you see | What to do |
|---|---|
| `Connection timed out` | Make sure both computers are on the same Wi-Fi and the desktop is on and awake. |
| `Permission denied (publickey)` | The desktop hasn't added the key from setup step 3 yet. |
| `Bad passphrase` / asks again | You typed the passphrase wrong. Try again. |
| `No such file or directory` | Check the file name and that you `cd`'d into the right folder. |
| It worked before but now times out | The desktop's address may have changed from `10.0.0.7`. Check on the desktop with `ipconfig`. |
