<div align="center">

# ✉️ cp

**Clear, warm, error-free emails and messages, from one command.**

Type `/cp`, add your context, and get a message ready to send.

[![Agent Skills](https://img.shields.io/badge/Agent_Skills-standard-2f81f7)](https://agentskills.io/specification)
![Claude](https://img.shields.io/badge/Claude-supported-d97757)
![ChatGPT](https://img.shields.io/badge/ChatGPT-supported-10a37f)
![Codex](https://img.shields.io/badge/Codex-supported-111111)
![Gemini CLI](https://img.shields.io/badge/Gemini_CLI-supported-4285f4)

[What it does](#what-it-does) · [Example](#example) · [Install](#install) · [Updating](#updating)

</div>

---

## What it does

`cp` is an Agent Skill that **writes a new email or message, or rewrites one you paste**. Give it whatever you have: who it's for, what you need, the key facts, or a rough draft.

| | Rule | What that means |
|:-:|---|---|
| 🙏 | **Warm, sincere thanks** | Thanks the reader for something specific. No flattery, no filler. |
| 🎯 | **Concise** | The point comes in the first one or two sentences. Paragraphs stay short, and any request is easy to act on. |
| 👋 | **Right salutation** | Opens with "Dear" and the name exactly as you use it: Dear Prof. X, Dear Mr. X, Dear Ms. X, Dear X ji. Asks for a name rather than writing "Sir/Madam." |
| 🇺🇸 | **American professional style** | American spelling and a direct, polite tone. No "do the needful," "kindly revert," "prepone," or "PFA." |
| ✅ | **Zero errors** | Checks grammar, spelling, punctuation, names, dates, numbers, and attachments against your context. |
| 🚫 | **No invented facts** | If a key detail is missing, it asks first. |
| 📋 | **Ready to copy** | One code block with clean spacing and no stray markdown: a subject line (for emails) and the message. Nothing else. |

Built on the open [Agent Skills standard](https://agentskills.io/specification), so one `cp/SKILL.md` works across assistants.

## Example

> `/cp make this better, to Prof. Miller`

<table>
<tr><th>❌ Before</th><th>✅ After</th></tr>
<tr>
<td valign="top">

```
Respected Sir,
I hope this mail finds you in good
health. I am writing to inform that I
have completed the literature review as
discussed. The 2023 survey papers you
suggested were very helpful. PFA the
same. Kindly revert with your valuable
feedback by Friday. Also can we prepone
our meeting to Thursday? Please do the
needful.
Regards,
Priya
```

</td>
<td valign="top">

```
Subject: Literature review draft and
meeting time

Dear Prof. Miller,

I've finished the literature review we
discussed and attached it here. Thank
you for pointing me to the 2023 survey
papers; they shaped the whole section.

Could you share your feedback by Friday?
Also, would you be open to moving our
meeting up to Thursday?

Best regards,
Priya
```

</td>
</tr>
</table>

Or start from scratch:

```
/cp to Ms. Lee: thank her for the intro call yesterday, ask for the pricing sheet by Monday
```

## Install

> [!IMPORTANT]
> Always install the whole `cp/` folder, not just the file inside it. The folder name must stay `cp` to match the skill's `name`.

First, clone the repo:

```bash
git clone https://github.com/dhruv-meshram/cp.git
cd cp
```

Then pick your platform:

| Platform | Method | Where it goes |
|---|---|---|
| Claude Code | Copy folder | `~/.claude/skills/` |
| Claude (web & desktop) | Upload zip | Customize › Skills |
| ChatGPT | Upload zip | Skills › Create |
| Codex | Copy folder | `~/.agents/skills/` |
| Gemini CLI | `gemini skills install` | `~/.gemini/skills/` |
| Other agents | Copy folder | `~/.agents/skills/` |
| No skill support | Paste instructions | Custom instructions field |

<details>
<summary><b>Claude Code</b></summary>

<br>

```bash
# Personal (all projects)
mkdir -p ~/.claude/skills && cp -r cp ~/.claude/skills/

# One project only (run from that project's root)
mkdir -p .claude/skills && cp -r /path/to/cp/cp .claude/skills/
```

Start a new session, then type `/cp`.

</details>

<details>
<summary><b>Claude (claude.ai web and desktop apps)</b></summary>

<br>

1. Zip the folder, keeping `cp/` as the top level: `zip -r cp.zip cp`
2. In **Settings › Capabilities**, make sure **Code execution and file creation** is on.
3. Go to **Customize › Skills**, click **+**, choose **Create skill › Upload a skill**, and upload `cp.zip`.
4. Turn the skill on, then type `/cp` in a chat.

On Team and Enterprise plans, an admin may need to enable Skills in Organization settings first.

</details>

<details>
<summary><b>ChatGPT</b></summary>

<br>

1. Zip the folder: `zip -r cp.zip cp`
2. Open **Skills**, select **Create › Upload from your computer**, and upload `cp.zip`.
3. Once ChatGPT finishes scanning the skill, type `/cp` in a chat.

Menu names can vary by plan. If you don't see Skills, look under Plugins.

</details>

<details>
<summary><b>Codex (OpenAI)</b></summary>

<br>

```bash
# Personal (all repos)
mkdir -p ~/.agents/skills && cp -r cp ~/.agents/skills/

# One repo only (run from that repo's root)
mkdir -p .agents/skills && cp -r /path/to/cp/cp .agents/skills/
```

Codex picks up new skills automatically. Restart it if `cp` doesn't appear.

</details>

<details>
<summary><b>Gemini CLI</b></summary>

<br>

```bash
# Personal (default user scope)
gemini skills install /path/to/cp/cp

# One project only
gemini skills install /path/to/cp/cp --scope workspace
```

You can also copy the folder to `~/.gemini/skills/` yourself. Then run `/skills reload` and check that it shows up in `/skills list`. Gemini asks you to approve the skill the first time it activates.

</details>

<details>
<summary><b>Other agents</b></summary>

<br>

Many tools that support Agent Skills read from `~/.agents/skills/` (personal) or `.agents/skills/` (per project):

```bash
mkdir -p ~/.agents/skills && cp -r cp ~/.agents/skills/
```

Check your tool's documentation for its skills folder.

</details>

<details>
<summary><b>Assistants without skill support</b></summary>

<br>

For apps that only offer custom instructions, such as a Gemini Gem, a ChatGPT custom GPT, or a project's instructions:

1. Copy everything in `cp/SKILL.md` below the `---` frontmatter block.
2. Paste it into the instructions field.
3. Start your messages with `/cp` as usual.

</details>

## Updating

Pull the latest changes, then repeat the install step for your platform. For apps where you uploaded a zip, upload a fresh zip.

```bash
git pull
```

---

<div align="center">
<sub>Made for messages that get read, understood, and answered.</sub>
</div>
