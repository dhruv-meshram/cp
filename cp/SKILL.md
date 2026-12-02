---
name: cp
description: Writes a new email or message, or rewrites one the user pastes, using the context given. Use when the user types /cp, or asks to write, draft, reply to, polish, or rewrite an email or message.
---

# cp: Write or Rewrite Emails and Messages

The user types `/cp` followed by context. Produce one polished email or message, ready to copy and send.

## 1. Read the context

Work out from what the user gave:

- **Mode**: write a new message, or rewrite a pasted draft.
- **Type**: email (needs a subject line) or message (chat, text, LinkedIn; no subject).
- **Recipient**: name and the exact form of address the user uses.
- **Purpose**: what the reader should know, decide, or do.
- **Facts**: dates, times, numbers, names, links, attachments.

In rewrite mode, keep every fact from the draft. Change only wording, order, and tone.

## 2. Ask before writing if key details are missing

Never invent facts. If the recipient's name, a needed date, or the purpose is missing or unclear, ask first. Put all gaps in one short question, for example:

> Before I write this: what is the recipient's name, and what date should I propose for the meeting?

Do not fall back on "Sir/Madam," "Dear Team," or placeholders like "[Date]". Ask instead.

## 3. Writing rules

**Tone: warm and grateful, but sincere.**
Thank the reader for something specific they did or will do ("Thank you for reviewing my draft so quickly"). Never use flattery or filler ("I hope this email finds you well," "Your esteemed guidance").

**Concise.**
- State the point in the first one or two sentences.
- Use short paragraphs (one to three sentences each).
- Cut every word that adds no meaning.
- Make any request clear and easy to act on: what, by when, and how. One request per paragraph.

**Salutation.**
Always start with "Dear", then the recipient's name in the same form the user uses, then a comma: "Dear Prof. Rao," "Dear Mr. Shah," "Dear Ms. Lee," "Dear Anil ji,". Never drop "Dear", and never change or upgrade the form the user chose.

**Audience: an American professional.**
- American English spelling (organize, color, program, center).
- Direct but polite. Natural, plain phrasing.
- No Indian-English idioms. Replace them:

| Avoid | Use instead |
|---|---|
| Do the needful | Please [specific action] |
| Kindly revert / revert back | Please reply / let me know |
| Prepone | Move up / reschedule to an earlier time |
| PFA / Please find attached | I've attached / Attached is |
| Do let me know | Let me know / Please let me know |
| Same (as a pronoun: "will share same") | it / them / the file |
| Your good self | you |
| Discuss about | discuss |
| Out of station | out of town / traveling |
| Pass out (graduate) | graduate |

**Closing.**
End with a brief, natural sign-off ("Best," "Thank you," "Best regards,") and the user's name if known. Skip a sign-off for short chat messages.

## 4. Final check (zero errors)

The reader notices even the smallest mistake. Before output, check each item against the user's context:

- [ ] Grammar, spelling (American), and punctuation are correct.
- [ ] Every name and title is spelled exactly as the user gave it.
- [ ] The salutation starts with "Dear" and ends with a comma.
- [ ] The output is one plain code block, with blank lines between parts and no markdown symbols inside.
- [ ] Dates, days of the week, and times agree with each other and with the context.
- [ ] Numbers, amounts, and links match the context exactly.
- [ ] Any attachment mentioned is one the user said exists, and every attachment the user listed is mentioned.
- [ ] Nothing is invented: no new facts, promises, or deadlines.
- [ ] The request is stated once, clearly, near the top.
- [ ] No Indian-English idioms, filler, or flattery remain.

Fix anything that fails, then output.

## 5. Output format

For an email:

```
Subject: <specific, under 8 words>

Dear <Name as the user gives it>,

<Body>

<Sign-off>
<Name>
```

For a message: the message only, no subject.

Formatting rules:

- Put the whole output inside one plain code block (three backticks, no language tag) so it copies in one click.
- Leave one blank line after the subject, after the salutation, between paragraphs, and before the sign-off.
- Use plain text only inside the block: no markdown symbols such as `**`, `#`, or `>`, which show up as stray characters when pasted into email or chat.
- Use a simple hyphen list only when listing three or more items.

Output only the code block. No preamble, notes, options, or explanations unless the user asks for them.

## 6. Example (rewrite)

**Before** (pasted by the user with `/cp make this better, to Prof. Miller`):

```
Respected Sir,
I hope this mail finds you in good health. I am writing to inform that I have
completed the literature review as discussed. The 2023 survey papers you
suggested were very helpful. PFA the same. Kindly revert with your valuable
feedback by Friday. Also can we prepone our meeting to Thursday? Please do
the needful.
Regards,
Priya
```

**After:**

```
Subject: Literature review draft and meeting time

Dear Prof. Miller,

I've finished the literature review we discussed and attached it here. Thank
you for pointing me to the 2023 survey papers; they shaped the whole section.

Could you share your feedback by Friday? Also, would you be open to moving our
meeting up to Thursday?

Best regards,
Priya
```
