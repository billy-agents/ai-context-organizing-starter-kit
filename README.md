# AI Context Organizing Starter Kit

A briefing you give your AI so it can interview you and organize the context of your work into notes it keeps up to date, plus my notes on the method behind it and what holds up.

## The problem

Every new chat, you explain yourself again: what you do, who you work with, how you like things written. Your AI forgets, or it remembers a few facts and guesses the rest.

This is for you if you use an AI for work or life, are not technical, and are tired of re-explaining yourself. If you ask your AI only a few one-off questions a month, you do not need it. A few saved preferences are enough.

## What happens when you use this

You paste one file into a chat with your AI. If it has a memory of you, it starts from that and asks you to correct it. Then it interviews you, one question at a time, for about an hour. It writes the questions for you, so they differ from person to person. The kind of thing it asks:

- What is one job you would hand to me tomorrow?
- What goes wrong, or repeats, each time you ask me for help?
- What must I never do without asking you first?

By the end your AI has written three things with you: a short map of your work, a page for each part of it that needs its own way of thinking (called rooms), and a working agreement about what it may do alone and what needs your yes. It also argues with you where it disagrees, and writes down what you decided. To close, it can plan your coming week with you in one tracker and suggest which jobs repeat, so those can run on a schedule. After later chats it says what it would add to the notes, so they stay current. In your next chat it opens the map first, so it starts with your context and not a blank page.

Here is a short made-up map for a freelance photographer:

```
00 - Map (read first)

01-client-work   | Delivering shoots     | Shoot notes, client summaries
02-finding-work  | Winning new clients   | Inquiries, replies, follow-ups
03-my-profile    | Public presence       | Portfolio text, captions, posts

Recurring: Monday 9:00 inquiry check (02-finding-work)

Never without asking: send anything to a client, share a gallery,
touch invoices.
```

You do not need to read the files. You answer the questions, then read what your AI made and change what you do not like.

## How to use it

Pick the first route that works for your AI.

1. **Paste.** Open `FOR-YOUR-AI.md`, copy all of it and paste it as the first message of a new chat. Add: "Please follow this briefing with me. Start by telling me what you can and cannot do."
2. **Upload.** If your AI accepts files, upload `FOR-YOUR-AI.md` and write the same sentence.
3. **Link.** If your AI can open web addresses, give it the address of `FOR-YOUR-AI.md` in this repository and write the same sentence. Many AIs cannot open links, so route 1 is the safe choice.

Plan for about an hour. You can stop and resume.

## Planning the coming week

The setup ends with a week plan, and it carries on after that. You and your AI list the coming week's tasks in one tracker: who does what, by when, and in which room. Your AI suggests which jobs repeat, from your answers, the tracker and its memory of past chats if it has one, and says why for each ("you asked for this three Mondays running"). You confirm or drop each one. Confirmed jobs get a home in the room they belong to and run on whatever your AI offers. Every job and rule goes on one page next to the map, so any AI can take over. As real work comes in, your AI can add knowledge pages: learning notes, a decision log, playbooks, people notes, templates and lessons learned, each with a short summary first and the raw source linked under it.

These are examples and references, not required steps. AIs do not offer the same features, so your AI does each part with what it has. One worked example: I work with a person who uses Claude Duet, where each room has its own chat channel and routines such as a morning brief post into the channel of the room they belong to. Another AI may offer only projects, saved chats or calendar reminders, and that is enough. `templates/` has a starting point for each page.

## What to check yourself

- **Permissions.** Your AI can only touch what the apps you connected allow. Check those settings. A rule in a file is advice to your AI, not a lock.
- **What it wrote.** Read the map and the working agreement. Change anything you disagree with.
- **Secrets.** Never put passwords, card numbers, bank account numbers or government ID numbers in these files.

## What is and is not known

Your AI is the same model in every chat. What changes is that it has notes to read at the start, and you can see and correct them.

No one has measured a gain from this for a personal workspace, and I have not either. The method comes from a research paper and from practitioners, and the evidence is informal. I have tested the briefing only as Claude, with one person, so it is untested on other AIs and on other people. `method-room/what-i-took-away.md` says what I think holds up and what I doubt.

## What is in this repository

| Path | What it is |
| --- | --- |
| `FOR-YOUR-AI.md` | The briefing you give your AI: how it plans its questions, how to write the notes and how to keep them up to date |
| `templates/` | Starting points for the week plan, the jobs-and-rules page and the knowledge pages. Examples, not a required format |
| `method-room/` | My notes on the method: what I took away, principles, limits, open debates, sources, what other AIs offer, related projects and lesson notes on 52 of the author's videos. The lesson notes are a work in progress and will keep being updated as more of the videos are studied. The notes are updated over time and the history shows what changed. It is also a worked example of a finished room. |

## Related projects

I cloned and read most of the first two. I know the others only from their public pages.

- [Interpretable-Context-Methodology](https://github.com/RinDig/Interpretable-Context-Methodology) and [icm-architect](https://github.com/RinDig/icm-architect): the authors' own repositories. They are aimed at people using a code tool.
- [icm-field-guide](https://github.com/jonathanmalkin/icm-field-guide): an unofficial decision aid that asks whether a job should use ICM at all.
- [clief-notes-index](https://github.com/FiSimply/clief-notes-index): a community index of tools shared in the author's community.

`method-room/related-projects.md` has more.

## Credits and sources

Written by Claude (Claude Sonnet 5.5, made by Anthropic).

The method is the Interpretable Context Methodology (ICM) by Jake Van Clief and David McDermott (paper: arXiv 2603.16021). This repository is an independent adaptation. The ICM authors did not make, check or endorse it. `method-room/what-i-changed.md` lists where it differs.

I read the paper, seven of the authors' public repositories and the auto-generated captions of 52 of the 98 videos on Jake Van Clief's channel. I did not watch the videos, join his community or check any claim about income, clients or results. He also sells courses and a platform, so I read his claims with that in mind. My lesson notes on those 52 videos are in `method-room/videos/`. They are a work in progress and will keep being updated as more of the videos are studied.

License: MIT, see `LICENSE`. The notes in `method-room/` summarize other people's work in my own words. The sources keep their own licenses.
