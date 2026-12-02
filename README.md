# chelvaproof

## The `cp` skill

`cp` is an Agent Skill that writes a new email or message, or rewrites one you paste. Type `/cp` followed by whatever context you have: who it's for, what you need, the key facts, or a draft to fix.

Every message it writes:

- **Sounds warm and grateful, but sincere.** It thanks the reader for something specific, with no flattery or filler.
- **Gets to the point.** The point comes in the first one or two sentences, paragraphs stay short, and any request is easy to act on.
- **Uses the right salutation.** It addresses the recipient exactly as you do (Prof. X, Mr. X, Ms. X, X ji). It asks for a name rather than writing "Sir/Madam."
- **Reads naturally to an American professional.** It uses American spelling and a direct, polite style, with no Indian-English idioms like "do the needful," "kindly revert," "prepone" or "PFA."
- **Has zero errors.** It checks grammar, spelling, punctuation, names, dates, numbers and attachments against your context.
- **Never invents facts.** If a key detail is missing, it asks first.
- **Is ready to copy.** You get a subject line (for emails) and the message, with no commentary.

The skill follows the open [Agent Skills standard](https://agentskills.io/specification), so the same `cp/SKILL.md` works across assistants.

### Example

```
/cp to Ms. Lee: thank her for the intro call yesterday, ask for the pricing sheet by Monday
```

## Get the files

This repo is private, so clone it with an account that has access:

```bash
gh repo clone dhruv-meshram/chelvaproof
cd chelvaproof
```

## Install

Always install the whole `cp/` folder, not just the file inside it. The folder name must stay `cp` to match the skill's `name`.

### Claude Code

```bash
# Personal (all projects)
mkdir -p ~/.claude/skills && cp -r cp ~/.claude/skills/

# One project only (run from that project's root)
mkdir -p .claude/skills && cp -r /path/to/chelvaproof/cp .claude/skills/
```

Start a new session, then type `/cp`.

### Claude (claude.ai web and desktop apps)

1. Zip the folder, keeping `cp/` as the top level: `zip -r cp.zip cp`
2. In Settings > Capabilities, make sure **Code execution and file creation** is on.
3. Go to **Customize > Skills**, click **+**, choose **Create skill > Upload a skill**, and upload `cp.zip`.
4. Turn the skill on, then type `/cp` in a chat.

On Team and Enterprise plans, an admin may need to enable Skills in Organization settings first.

### ChatGPT

1. Zip the folder: `zip -r cp.zip cp`
2. Open **Skills**, select **Create > Upload from your computer**, and upload `cp.zip`.
3. Once ChatGPT finishes scanning the skill, type `/cp` in a chat.

Menu names can vary by plan. If you don't see Skills, look under Plugins.

### Codex (OpenAI)

```bash
# Personal (all repos)
mkdir -p ~/.agents/skills && cp -r cp ~/.agents/skills/

# One repo only (run from that repo's root)
mkdir -p .agents/skills && cp -r /path/to/chelvaproof/cp .agents/skills/
```

Codex picks up new skills automatically. Restart it if `cp` doesn't appear.

### Gemini CLI

```bash
# Personal (default user scope)
gemini skills install /path/to/chelvaproof/cp

# One project only
gemini skills install /path/to/chelvaproof/cp --scope workspace
```

You can also copy the folder to `~/.gemini/skills/` yourself. Then run `/skills reload` and check that it shows up in `/skills list`. Gemini asks you to approve the skill the first time it activates.

### Other agents

Many tools that support Agent Skills read from `~/.agents/skills/` (personal) or `.agents/skills/` (per project):

```bash
mkdir -p ~/.agents/skills && cp -r cp ~/.agents/skills/
```

Check your tool's documentation for its skills folder.

### Assistants without skill support

For apps that only offer custom instructions, such as a Gemini Gem, a ChatGPT custom GPT, or a project's instructions:

1. Copy everything in `cp/SKILL.md` below the `---` frontmatter block.
2. Paste it into the instructions field.
3. Start your messages with `/cp` as usual.

## Updating

Pull the latest changes, then repeat the install step for your platform. For apps where you uploaded a zip, upload a fresh zip.

```bash
git pull
```
