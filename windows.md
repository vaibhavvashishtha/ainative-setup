# Windows 10 or 11

> The short version is on the [front page](README.md). This page has more detail, including Claude Code.

About 20 minutes. You need an internet connection and permission to install apps. On a locked-down work laptop,
use [Codespaces](codespaces.md) instead.

## 1. Install VS Code, Git and Node

Open **PowerShell** (Start menu → type `PowerShell` → open it; you don't need "Run as administrator") and paste
these one at a time. Accept any prompts.

```powershell
winget install -e --id Microsoft.VisualStudioCode
winget install -e --id Git.Git
winget install -e --id OpenJS.NodeJS.LTS
```

No `winget`? Download the installers instead: [VS Code](https://code.visualstudio.com/),
[Git for Windows](https://git-scm.com/download/win) (keep the default options) and
[Node.js LTS](https://nodejs.org/).

**Close PowerShell and open a new one**, then check:

```powershell
node -v      # v22 or later
git --version
```

## 2. Use Git Bash for the labs

The lab scripts are Bash scripts. Git installed **Git Bash** for you; use it for every lab command.

1. Open VS Code. Press **Ctrl + Shift + P**, type `Terminal: Select Default Profile`, pick **Git Bash**.
2. Open a terminal: **Terminal → New Terminal**. The prompt ends with `$`.
3. Tell npm to run lab scripts with Git Bash too (paste in that terminal, once):

   ```bash
   npm config set script-shell "C:\\Program Files\\Git\\bin\\bash.exe"
   ```

## 3. Tell Git who you are

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

## 4. Add your AI assistant

Do **B**, **C**, or both.

### B. GitHub Copilot Free

1. Make a free account at [github.com](https://github.com/signup) if you don't have one.
2. In VS Code, click the **Accounts** icon (bottom left) → **Sign in with GitHub to use GitHub Copilot**. Follow the
   browser steps. With no paid plan, you get **Copilot Free**.
3. Open the chat: **Ctrl + Alt + I**. At the bottom of the chat, set the mode to **Agent**.

Copilot Free has a monthly limit on chat and agent use. See how much you've used at
[github.com/settings/copilot](https://github.com/settings/copilot).

### C. Claude Code

Install it in **PowerShell**:

```powershell
irm https://claude.ai/install.ps1 | iex
```

Close and reopen VS Code, then check in the Git Bash terminal: `claude --version`.

Now connect it. Pick one:

- **You have a Claude Pro or Max subscription:** run `claude` and follow the sign-in steps. Done.
- **You don't:** use **OpenRouter**, which charges per use.
  1. Make an account at [openrouter.ai](https://openrouter.ai/), add a few dollars of credit, and create an API key.
     Set a **credit limit** on the key.
  2. Open (or create) the file `C:\Users\<you>\.claude\settings.json` in VS Code and add this, with your key in
     place of the placeholder. If the file already has settings, keep them and add the `env` part:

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

Optional: install the **Claude Code** extension in VS Code (Extensions → search `Claude Code`, publisher
Anthropic) to use it in a side panel. The terminal works just as well.

## 5. Get your lab and check it

In the Git Bash terminal:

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
| `node`, `git` or `claude`: command not found | Close **every** VS Code and terminal window and open them again. Still missing? Run the install again |
| `node -v` is older than 22 | `winget upgrade OpenJS.NodeJS.LTS`, then open a new terminal |
| `npm run doctor` fails straight away with a Windows or WSL error | Step 2.3 (`npm config set script-shell …`) wasn't run, or Git isn't in `C:\Program Files\Git`. Run `where bash` in Git Bash and use that path |
| Scripts won't run in PowerShell ("running scripts is disabled") | Use the Git Bash terminal for lab commands, not PowerShell |
| `git config` errors about your identity when you commit | Step 3 |
| `claude not found` in the doctor, and you only use Copilot | Expected; ignore that line |
| Claude Code: authentication error with OpenRouter | Check the key in `settings.json`, that the address is exactly `https://openrouter.ai/api`, and that your OpenRouter credit isn't used up. Restart `claude` |
| Claude Code: model not allowed, or a cost surprise | `npm run pin-sonnet`, then restart `claude` |
| Copilot says you've reached your limit | Wait for the monthly reset, or switch to Claude Code (option C) |

Sources: [Claude Code setup](https://code.claude.com/docs/en/setup),
[OpenRouter: Claude Code](https://openrouter.ai/docs/cookbook/coding-agents/claude-code-integration),
[GitHub Copilot plans](https://github.com/features/copilot/plans). Checked December 2026.
