# Ubuntu 22.04 or 24.04

> The short version is on the [front page](README.md). This page has more detail, including Claude Code.

About 15 minutes. You need an internet connection and `sudo` (your login password). Other Debian-based Linux
versions work the same way.

## 1. Install Git, Node and VS Code

Open a terminal (**Ctrl + Alt + T**) and paste these one at a time:

```bash
sudo apt update
sudo apt install -y git curl ca-certificates
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
sudo snap install code --classic
```

The third line adds the official Node.js 22 package source, so `apt` installs Node 22 (Ubuntu's own `nodejs` is
too old). No `snap`? Download the `.deb` from [code.visualstudio.com](https://code.visualstudio.com/) and run
`sudo apt install ./code_*.deb` in its folder.

Check:

```bash
node -v      # v22 or later
git --version
```

## 2. Tell Git who you are

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

## 3. Add your AI assistant

Do **B**, **C**, or both.

### B. GitHub Copilot Free

1. Make a free account at [github.com](https://github.com/signup) if you don't have one.
2. Open VS Code (`code`). Click the **Accounts** icon (bottom left) → **Sign in with GitHub to use GitHub
   Copilot**, and follow the browser steps. With no paid plan, you get **Copilot Free**.
3. Open the chat: **Ctrl + Alt + I**. At the bottom of the chat, set the mode to **Agent**.

Copilot Free has a monthly limit on chat and agent use. See how much you've used at
[github.com/settings/copilot](https://github.com/settings/copilot).

### C. Claude Code

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Open a new terminal, then check: `claude --version`. If it says command not found, run
`echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc` and open a new terminal.

Now connect it. Pick one:

- **You have a Claude Pro or Max subscription:** run `claude` and follow the sign-in steps. Done.
- **You don't:** use **OpenRouter**, which charges per use.
  1. Make an account at [openrouter.ai](https://openrouter.ai/), add a few dollars of credit, and create an API key.
     Set a **credit limit** on the key.
  2. Open the settings file: `mkdir -p ~/.claude && code ~/.claude/settings.json`. Add this, with your key in place
     of the placeholder. If the file already has settings, keep them and add the `env` part:

     ```json
     {
       "env": {
         "ANTHROPIC_BASE_URL": "https://openrouter.ai/api",
         "ANTHROPIC_AUTH_TOKEN": "<your OpenRouter key>",
         "ANTHROPIC_API_KEY": ""
       }
     }
     ```

     `ANTHROPIC_API_KEY` stays empty on purpose. Don't add `/v1` to the address.
  3. Make the file readable only by you: `chmod 600 ~/.claude/settings.json`.

Optional: install the **Claude Code** extension in VS Code (Extensions → search `Claude Code`, publisher
Anthropic) to use it in a side panel. The terminal works just as well.

## 4. Get your lab and check it

```bash
cd ~
git clone https://github.com/vaibhavvashishtha/c1-spec-boundaries-lab.git
cd c1-spec-boundaries-lab
code .                  # opens the lab in VS Code
npm ci
npm run pin-sonnet      # Claude Code users: keeps you on Sonnet (cheaper, and what the labs expect)
npm run doctor          # ends with ALL GOOD
```

Claude Code users: run `claude`, type `/status` (it shows your model and connection), then `/exit`.

## If something goes wrong

| You see | Do this |
|---|---|
| `node -v` shows v12 or v18 | Ubuntu's old Node is still first. Run step 1's `curl … setup_22.x` and `apt install` lines again, then open a new terminal |
| `npm ci` fails with `EACCES` (permission denied) | Don't use `sudo` for npm. Delete the lab folder and clone it again as yourself |
| `claude: command not found` | Step 3 C: add `~/.local/bin` to your PATH, then open a new terminal |
| `git config` errors about your identity when you commit | Step 2 |
| `claude not found` in the doctor, and you only use Copilot | Expected; ignore that line |
| Paste doesn't work in the terminal | **Ctrl + Shift + V** |
| Claude Code: authentication error with OpenRouter | Check the key in `settings.json`, that the address is exactly `https://openrouter.ai/api`, and that your OpenRouter credit isn't used up. Restart `claude` |
| Claude Code: model not allowed, or a cost surprise | `npm run pin-sonnet`, then restart `claude` |
| Copilot says you've reached your limit | Wait for the monthly reset, or switch to Claude Code (option C) |

Sources: [Claude Code setup](https://code.claude.com/docs/en/setup),
[NodeSource distributions](https://github.com/nodesource/distributions),
[OpenRouter: Claude Code](https://openrouter.ai/docs/cookbook/coding-agents/claude-code-integration),
[GitHub Copilot plans](https://github.com/features/copilot/plans). Checked December 2026.
