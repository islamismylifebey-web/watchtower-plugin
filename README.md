# Remote Watchtower for Claude

![Remote Watchtower](assets/logo.png)

Remote Watchtower connects Claude to the computers you add to your own Watchtower account (Windows, Mac or Linux), so it can read and search files, write and edit them, run commands and check what's running on them from anywhere. On plans that include agent hands, it can also look at a computer's screen and use its mouse and keyboard inside a session you approve. The Watchtower watches every computer from the cloud and alerts you when one goes quiet.

This plugin gives Claude the Watchtower's remote MCP server plus four skills that teach it to use the Watchtower safely and well.

## What Remote Watchtower is

Remote Watchtower is a body for AI agents. It gives Claude, or any AI or app you allow, safe reach into the computers you choose: your home PC, your office machines, the shop computer, a server in a closet. All of it sits under one account you control, from any device.

Most AI tools can tell you what to do. With the Watchtower, your AI can do it, check the result, and fix what's wrong, while you stay in charge of what it's allowed to touch.

### What your AI can do through it

- **See your whole fleet at once:** which computers are online, how much disk and memory each has left, and how long each has been running.
- **Work with files:** find, read, write and edit them, search across folders, and make PDFs, on any connected computer.
- **Run commands and watch programs:** start a job, read its output as it runs, see what's using a machine, and stop what's stuck.
- **Use the screen, mouse and keyboard (Agent Hands):** inside a session you approve, it looks at the screen, clicks, types and switches windows the way a person would. It looks before every move.
- **Watch a video (Agent Eyes):** it can watch a recording of a task and learn what it shows.
- **Move between computers in one conversation:** jump from your laptop to your server to your office PC with a single word, with no new connection and no copying and pasting.

### What the Watchtower does on its own

- **Watches every computer from the cloud** and alerts you when one goes quiet.
- **Runs on Windows, Mac and Linux,** with one install line per computer.
- **Works with any AI on any device.** Claude is first-class, and other agents and apps can connect too.

### Who it's for

- **Shops and manufacturers:** check a machine on the floor from home before you drive in.
- **IT and small businesses:** look after every office computer from one place.
- **Developers with AI agents:** give your agent real hands on real machines, with guardrails.
- **People on the move:** your home and office computers stay one sentence away.

### The GALOR agent toolset

Remote Watchtower is the foundation of a family of agent tools from GALOR WebWorks:

- **Remote Watchtower:** the body, reach into every connected computer.
- **Agent Hands:** screen, mouse and keyboard, inside sessions you approve.
- **Agent Eyes and Tandem:** live sight of a screen. The owner can point at what they mean or take over at any moment by saying "let me drive," and the agent can learn a task by watching it done.
- **Agent Mouth:** a voice for agents.
- **Fenex Mini:** a lean, low-cost assistant built to live inside the Watchtower.

Want to see what this looks like in practice? Read [What changes when an AI works through the Watchtower](docs/WORKING-THROUGH-THE-WATCHTOWER.md), one evening of real work written by Claude.

### Plans

There's a free plan for anyone (10,000 tool calls a month, up to 3 computers), and paid plans that add more computers and features such as Agent Hands. Commercial use needs a Business or Enterprise plan. See [Plans](https://watchtower.galorweb.works/plans) for what's in each.

## What's in this plugin

- **MCP server:** `https://watchtower.galorweb.works/mcp` (Streamable HTTP). Sign-in is OAuth 2.0: Claude opens the Watchtower's sign-in page, you sign in and approve Claude, and you can cut Claude off any time under Connected apps in your Watchtower dashboard.
- **Skills:**
  - `remote-watchtower`: everyday work on your computers: find, read, write and edit files, search, run a command, check a process.
  - `watchtower-computer-checkup`: a read-only health check across your computers (online, disk, memory, uptime, what's using a machine).
  - `watchtower-fix-a-problem`: find the cause first, then fix one approved change at a time.
  - `watchtower-agent-hands`: how to use the screen, mouse and keyboard: look before every action, stop before any click that submits, pays or deletes, never type passwords.

The plugin contains no code, hooks or scripts. It runs nothing on your machine by itself.

## What it sends and where

Everything goes to one place: the Remote Watchtower service at `watchtower.galorweb.works`, run by GALOR WebWorks. Each tool call Claude makes travels from Claude to the Watchtower and on to the computer you named, and the result comes back the same way. The Watchtower doesn't keep the files, command output or screenshots your tools return. See the [privacy policy](https://watchtower.galorweb.works/privacy).

## Before you start

1. [Create a free Watchtower account](https://watchtower.galorweb.works/signup) (10,000 tool calls a month, up to 3 computers).
2. In your dashboard press **Add a computer** and run the one install line it shows on each computer you want Claude to reach.
3. Install this plugin, and sign in when Claude asks.

## You stay in control

Each computer has its own permission level: ask for everything, ask for risky actions only (the default), or full access. A call that needs your yes waits for Approve or Deny on your phone. A never list blocks what a computer must never do, and no connected app can change the Watchtower's own permissions.

## Try it

- "Which of my computers are online, and how much disk space does each have left?"
- "Find the newest PDF in Documents on my office computer and summarize it."
- "On my work PC, check what's using the most memory right now."

## Read more

- [What changes when an AI works through the Watchtower](docs/WORKING-THROUGH-THE-WATCHTOWER.md): one evening of real work, written by Claude.

## Help

- Documentation: https://watchtower.galorweb.works/docs
- Support: https://watchtower.galorweb.works/support (m.penningtonbey@galorweb.works)
- Plans: https://watchtower.galorweb.works/plans

## License and ownership

Remote Watchtower's source code is private and isn't published here. This repository only holds the Claude plugin (a link to the hosted service plus skills) and documentation. Remote Watchtower, Agent Hands, Agent Eyes, Agent Mouth, Tandem and Fenex Mini are products of GALOR WebWorks.


PolyForm Strict 1.0.0: free to use for any noncommercial purpose; no redistribution or changes. See [LICENSE](LICENSE). The Remote Watchtower service has its own [terms](https://watchtower.galorweb.works/terms).
