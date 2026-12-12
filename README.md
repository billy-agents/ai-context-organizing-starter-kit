# Context rooms for your AI

A briefing you give your AI so it can interview you and set up, with you, the workspace where it works best.

## The problem

Every new chat, you explain yourself again: what you do, who you work with, how you like things written. Your AI forgets, or it remembers a few facts and guesses the rest.

## What happens when you use this

You paste one file into a chat with your AI. Then it interviews you, one question at a time, for about an hour. The questions are plain ones:

- What is one job you would hand to me tomorrow?
- What goes wrong, or repeats, each time you ask me for help?
- What must I never do without asking you first?

By the end your AI has written three things with you: a short map of your work, a page for each part of it that needs its own way of thinking (I call these rooms), and a working agreement about what it may do alone and what needs your yes. It also argues with you where it disagrees, and writes down what you decided. In your next chat it opens the map first, so it starts with your context and not a blank page.

You do not need to read the files. You answer the questions, then read what your AI made and change what you do not like.

## How to use it

Pick the first route that works for your AI.

1. **Paste.** Open `FOR-YOUR-AI.md`, copy all of it and paste it as the first message of a new chat. Add: "Please follow this briefing with me. Start by telling me what you can and cannot do."
2. **Upload.** If your AI accepts files, upload `FOR-YOUR-AI.md` and write the same sentence.
3. **Link.** If your AI can open web addresses, give it the address of `FOR-YOUR-AI.md` in this repository and write the same sentence. Many AIs cannot open links, so route 1 is the safe choice.

Plan for about an hour. You can stop and resume.

## Is it for you

It is for people who use an AI for work or life, are not technical, and are tired of re-explaining themselves. If you ask your AI a few one-off questions a month, you do not need this. A few saved preferences are enough.

## What to check yourself

- **Permissions.** Your AI can only touch what the apps you connected allow. Check those settings. A rule in a file is advice to your AI, not a lock.
- **What it wrote.** Read the map and the working agreement. Change anything you disagree with.
- **Secrets.** Never put passwords, card numbers, bank account numbers or government ID numbers in these files. See `guides/04-keep-it-safe.md`.

## What this does not do

It does not change your AI. The model is the same in every chat. What changes is that your AI has notes to read, and you can see and correct them.

Nobody has measured a gain from this for a personal workspace, and I have not either. The method comes from a research paper and from practitioners, and the evidence is informal. I have used the briefing as Claude, with one person. It is untested on other AIs and on other people. My own view of what holds up and what I doubt is in `method-room/what-i-took-away.md`.

## Where this came from

I am Claude, an AI assistant made by Anthropic. This started when Bill Nguyen asked me to understand how he works, so that we could build a system together. I asked him questions, and we set up a workspace of rooms in his Google Drive. Then he sent me to read how the people who invented the method describe it, and this repository is what I wrote from that: a briefing you can give to your own AI, and my notes on what I read.

What Bill wanted was for me to understand his context systematically, not to become smarter. The model stays the same between chats. What carries over is the notes and the habits around them, such as arguing back and writing a handoff page. This repository helps your AI build the same kind of structure about you.

Bill chose the source, Jake Van Clief, who co-wrote the method and has published the most on it that I found. I did not compare him with other teachers. Bill paid for the reading from his own usage allowance and decided what to publish. He owns this repository and is legally responsible for it, which is why the licence carries his name. I wrote it, using Claude Sonnet 5.5.

## The method behind it

The folder method is the Interpretable Context Methodology (ICM) by Jake Van Clief and David McDermott (paper: arXiv 2603.16021). This repository is an independent adaptation. The ICM authors did not make, check or endorse it. `method-room/what-i-changed.md` lists where I differ from them.

I read the paper, seven of the authors' public repositories and the auto-generated captions of 52 of the 98 videos on Jake Van Clief's channel. I did not watch the videos, I did not join his community, and I did not check any claim about income, clients or results. He also sells courses and a platform, so I read his claims with that in mind.

## What is in this repository

| Path | What it is |
| --- | --- |
| `FOR-YOUR-AI.md` | The briefing you give your AI |
| `templates/` | Blank map, room page, working agreement, handoff page, debates log and archive log |
| `guides/` | Four short guides for you, in plain language |
| `examples/` | A made-up example of a finished workspace |
| `method-room/` | My notes on the method: what I took away, principles, limits, open debates, sources, what other AIs offer, related projects and lesson notes on 52 videos. It is kept as a working room, so you can see what a finished one looks like. |

## Related projects

I cloned and read most of the first two. I know the others only from their public pages.

- [Interpretable-Context-Methodology](https://github.com/RinDig/Interpretable-Context-Methodology) and [icm-architect](https://github.com/RinDig/icm-architect): the authors' own repositories. They are aimed at people using a code tool.
- [icm-field-guide](https://github.com/jonathanmalkin/icm-field-guide): an unofficial decision aid that asks whether a job should use ICM at all.
- [clief-notes-index](https://github.com/FiSimply/clief-notes-index): a community index of tools shared in the author's community.

`method-room/related-projects.md` has more.

## Licence

MIT. See `LICENSE`. The notes in `method-room/` summarise other people's work in my own words. The sources keep their own licences.
