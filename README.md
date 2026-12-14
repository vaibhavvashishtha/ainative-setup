# Set up the course labs on your own computer

This is optional: the class lab already has everything set up. Follow these steps to practise on your own computer.
It takes about 20 minutes, and everything here is free.

You'll install **VS Code** (the editor), **Git** and **Node.js** (to get and run the labs), and **GitHub Copilot
Free** (the AI assistant).

## Step 1. Install the tools

### Windows 10 or 11

Open **PowerShell** from the Start menu (no need to run it as administrator) and paste these lines one at a time:

```powershell
winget install -e --id Microsoft.VisualStudioCode
winget install -e --id Git.Git
winget install -e --id OpenJS.NodeJS.LTS
```

Then:

1. Open **VS Code**. Press **Ctrl + Shift + P**, type `Terminal: Select Default Profile`, and choose **Git Bash**.
2. Open a terminal: **Terminal → New Terminal**. Use this terminal for everything below.
3. Paste this once, so the lab scripts run correctly on Windows:

   ```bash
   npm config set script-shell "C:\\Program Files\\Git\\bin\\bash.exe"
   ```

No `winget`? Download and run the installers from [code.visualstudio.com](https://code.visualstudio.com/),
[git-scm.com](https://git-scm.com/download/win) and [nodejs.org](https://nodejs.org/) (keep the default options).

### Ubuntu 22.04 or 24.04

Open a terminal (**Ctrl + Alt + T**) and paste these lines one at a time:

```bash
sudo apt update && sudo apt install -y git curl ca-certificates
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
sudo snap install code --classic
```

### Check

In the terminal:

```bash
node -v        # v22 or later
git --version
```

If a command isn't found, close every terminal and VS Code window and open them again.

## Step 2. Tell Git who you are

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

## Step 3. Turn on GitHub Copilot Free

1. Make a free account at [github.com/signup](https://github.com/signup) if you don't have one.
2. In VS Code, click the **Accounts** icon (bottom left) and sign in with GitHub. With no paid plan, you get
   **Copilot Free**.
3. Open the chat with **Ctrl + Alt + I**, and set the mode at the bottom of the chat to **Agent**.

Wherever a lab says `CLAUDE.md`, Copilot uses `.github/copilot-instructions.md` instead. Copilot Free has a monthly
limit; see what you've used at [github.com/settings/copilot](https://github.com/settings/copilot).

## Step 4. Get your lab and check it

Your trainer shares each session's lab link. This example uses Session 3–4's lab; use your session's name instead.

```bash
cd ~
git clone https://github.com/vaibhavvashishtha/c1-spec-boundaries-lab.git
cd c1-spec-boundaries-lab
code .
npm ci
npm run doctor
```

`npm run doctor` ends with **ALL GOOD**, or a numbered list of what to fix. It may also say `claude not found`: that
line is about Claude Code, which you haven't installed, so ignore it.

You're ready. Open the lab's instructions (`LAB.md` or `LAB-S<n>.md`) in VS Code and start.

---

## Optional: Claude Code, the tool used in class

Claude Code is not free: it needs a Claude subscription, or pay-as-you-go credit from OpenRouter. Install and
connect it with the [Windows](windows.md#c-claude-code) or [Ubuntu](ubuntu.md#c-claude-code) guide, then run
`npm run pin-sonnet` and `npm run doctor` in your lab. If you use an API key, never share it, commit it or paste
it into a chat, and set a spending limit on it.

## Can't install software? Use Codespaces

On a work laptop that blocks installs, use **GitHub Codespaces**: the same VS Code and terminal in your browser,
free for about 60 hours a month on a personal GitHub account, with Copilot already signed in. See
[codespaces.md](codespaces.md).

## Something not working?

| You see | Do this |
|---|---|
| `node`, `git` or `code`: command not found | Close every terminal and VS Code window, open them again |
| `node -v` is older than 22 | Windows: `winget upgrade OpenJS.NodeJS.LTS`. Ubuntu: run Step 1's `curl … setup_22.x` and `apt install` lines again |
| Windows: `npm run doctor` fails with a Windows or WSL error | You skipped Step 1's `npm config set script-shell` line, or you're not in the Git Bash terminal |
| Windows: "running scripts is disabled" | You're in PowerShell; use the Git Bash terminal in VS Code |
| Ubuntu: `npm ci` fails with `EACCES` | Don't use `sudo` with npm. Delete the lab folder and clone it again |
| Paste doesn't work in the Ubuntu terminal | **Ctrl + Shift + V** |
| Copilot says you've reached your limit | It resets monthly. Meanwhile, you can use Claude Code (see above) |
| Anything else | Send your trainer the full output of `npm run doctor` |

More detail for each computer: [windows.md](windows.md) · [ubuntu.md](ubuntu.md) · [codespaces.md](codespaces.md)
