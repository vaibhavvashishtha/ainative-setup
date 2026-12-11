# Set up the course labs on your own computer

These guides get the AI-Native Full-Stack Engineering labs running on your own computer, for free or close to it.
Every lab repo needs the same three things:

- **VS Code**, the editor;
- **Git and Node 22 or later**, to get and run the lab;
- **an AI coding assistant**: GitHub Copilot or Claude Code.

## Pick one way to work

| | Way | Cost | What you install | Choose it if |
|---|---|---|---|---|
| **A** | **GitHub Codespaces**: VS Code in your browser | Free monthly allowance on a personal GitHub account | Nothing | You can't install software (a locked-down work laptop) or want to skip setup |
| **B** | **VS Code + GitHub Copilot Free** | Free, with a monthly limit on chat and agent use | VS Code, Git, Node | You want a free setup on your own machine |
| **C** | **VS Code + Claude Code** | A Claude subscription, or pay-as-you-go OpenRouter credit | VS Code, Git, Node, Claude Code | You want the same tool we use in class |

Class demos use Claude Code (C). Copilot (B) covers most lab steps too: where a lab says `CLAUDE.md`, Copilot reads
`.github/copilot-instructions.md`, and you work in Copilot Chat's **Agent** mode. You can start with B and add C
later; nothing has to be undone.

## Then follow the guide for your computer

- **Windows 10 or 11** → [windows.md](windows.md)
- **Ubuntu 22.04 or 24.04** → [ubuntu.md](ubuntu.md)
- **Any computer, in the browser** → [codespaces.md](codespaces.md)

Each guide ends the same way: clone your lab, then `npm ci` and `npm run doctor`. The doctor ends with **ALL GOOD**,
or a numbered list of what to fix.

> **Using Copilot only?** Most labs' doctor also checks for Claude Code, so it lists `claude not found`. That
> line is expected for you; everything else should be ✓.

## Your lab repo

Your trainer shares the link to each session's lab repo. The guides use this one as the example:

```
https://github.com/vaibhavvashishtha/c1-spec-boundaries-lab
```

Swap in your session's repo name wherever you see `c1-spec-boundaries-lab`.

## Keep your keys to yourself

If you use Claude Code with an OpenRouter key, the key is like a password:

- never paste it into a lab repo, a commit, a chat or a screenshot;
- give it a credit limit on OpenRouter, so a mistake can't run up a bill;
- delete it on OpenRouter when the course ends.

## Something not working?

Each guide ends with a table of common problems. If yours isn't there, send your trainer the full output of
`npm run doctor` (it never shows keys).
