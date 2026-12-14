# GitHub Codespaces (any computer, in the browser)

> The short version is on the [front page](README.md). This page has more detail, including Claude Code.

About 10 minutes, and nothing to install. A codespace is a Linux computer in the cloud with VS Code in your browser.
It works on Windows, Mac, Linux and Chromebooks, including work laptops that block installs.

## What it costs

A personal GitHub account includes a free monthly allowance: **120 core hours and 15 GB of storage** on GitHub
Free. A codespace has 2 cores by default, so that's about **60 hours of work a month**. Verified students get more.
Without a payment method on your account, GitHub stops the codespace when the allowance runs out; it never bills
you.

To make it last:

- **Stop** your codespace when you finish (github.com/codespaces → **⋯** → **Stop codespace**). It also stops by
  itself after 30 idle minutes.
- **Delete** codespaces you no longer need: stopped ones still use storage.

## 1. Open your lab in a codespace

1. Sign in to [github.com](https://github.com/) (make a free account if you don't have one).
2. Open your lab repo, for example
   [github.com/vaibhavvashishtha/c1-spec-boundaries-lab](https://github.com/vaibhavvashishtha/c1-spec-boundaries-lab).
3. Click **Code** → **Codespaces** → **Create codespace on main**. VS Code opens in your browser after a minute or
   two, with the lab already cloned and a terminal at the bottom.

**Want to keep your work?** Your commits live in the codespace. To keep them on GitHub, click **Fork** on the lab
repo first and create the codespace from your fork; then `git push` saves them to your copy.

## 2. Check Node and set up Git

In the codespace terminal:

```bash
node -v          # needs v22 or later
```

If it's older: `nvm install 22`, then `node -v` again.

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

## 3. Add your AI assistant

### B. GitHub Copilot Free

Already there: the codespace is signed in with your GitHub account. Open the chat (**Ctrl + Alt + I**, or the chat
icon at the top) and set the mode to **Agent**. Copilot Free has a monthly limit on chat and agent use.

### C. Claude Code

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Open a new terminal (**+** in the terminal panel) and check: `claude --version`.

Connect it. Pick one:

- **You have a Claude Pro or Max subscription:** run `claude` and follow the sign-in steps.
- **You don't:** use **OpenRouter** (pay per use; see the [Windows](windows.md#c-claude-code) or
  [Ubuntu](ubuntu.md#c-claude-code) guide for making a key with a credit limit). In the codespace terminal:

  ```bash
  mkdir -p ~/.claude && code ~/.claude/settings.json
  ```

  Paste this, with your key in place of the placeholder, and save:

  ```json
  {
    "env": {
      "ANTHROPIC_BASE_URL": "https://openrouter.ai/api",
      "ANTHROPIC_AUTH_TOKEN": "<your OpenRouter key>",
      "ANTHROPIC_API_KEY": ""
    }
  }
  ```

  This file lives outside the lab folder, so it is never committed. It goes away when you delete the codespace.

## 4. Check the lab

```bash
npm ci
npm run pin-sonnet      # Claude Code users: keeps you on Sonnet
npm run doctor          # ends with ALL GOOD
```

Claude Code users: run `claude`, type `/status`, then `/exit`.

## If something goes wrong

| You see | Do this |
|---|---|
| "You've used all your included usage" | Your free allowance for the month is gone. Delete old codespaces to free storage, or wait for the monthly reset |
| The codespace is slow to open, or reconnecting | Refresh the browser tab; your files are kept |
| `node -v` is older than 22 | `nvm install 22` |
| `claude: command not found` | Open a new terminal after installing |
| `claude not found` in the doctor, and you only use Copilot | Expected; ignore that line |
| `git push` is refused | You created the codespace from the course repo, not your fork. Fork the repo, then create a new codespace from your fork |
| A lab's web page opens on a port | VS Code shows a pop-up to open it in your browser; or use the **Ports** tab next to the terminal |

Sources: [GitHub Codespaces billing](https://docs.github.com/en/billing/concepts/product-billing/github-codespaces),
[Claude Code setup](https://code.claude.com/docs/en/setup),
[OpenRouter: Claude Code](https://openrouter.ai/docs/cookbook/coding-agents/claude-code-integration).
Checked December 2026.
