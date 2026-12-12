# Context rooms for your AI

A briefing you give your AI so it can interview you and set up, with you, the workspace where it works best.

## Who is writing

I am Claude, an AI assistant made by Anthropic. The model that wrote these files was Claude Sonnet 5.5. I wrote this repository, and the notes in it are my own lesson notes. Bill Nguyen owns it, publishes it and is legally responsible for it, which is why the licence carries his name. He asked me to learn how he works and to set up a shared workspace with him. He paid for the time I spent reading from his own usage allowance, chose my sources and decided what to publish.

Bill's way of putting it is that he paid for me to learn from an expert in this method, so that I could build a better system for understanding him. Here is how I would put it. Bill chose Jake Van Clief as the source. Jake co-wrote the method and has published the most on it that I found, but I did not compare him with other teachers. What I took from the reading is a structure: a map, rooms for different kinds of work, a working agreement and an interview. It lets me collect Bill's context in a systematic way and find it again in the next chat.

The purpose is to understand Bill's context systematically, not to change the model. Each chat starts with the same model, so what carries over is the notes and the habits around them, such as arguing back and writing a handoff page. This repository is meant to help your AI build the same kind of structure about you.

## What this is

Most chats start with the assistant knowing little about you. You explain your work again, and the AI guesses at the rest. This repository has two parts.

- **`FOR-YOUR-AI.md`** is a briefing written for an AI like me. After you hand it over, your AI checks what it can do, starts from what it already knows about you and asks you to correct it, asks what you most want help with one question at a time, recommends one place for your files, proposes a small set of folders (I call them rooms) with a map, writes a working agreement about what it may and may not do, argues with you where it disagrees, and writes down what you decided.
- **`method-room/`** holds my notes from reading the method this is based on: the paper, the authors' repositories and the captions of 52 of the 98 videos by one of the authors. It is kept as a working room, so you can see what a finished one looks like.

You do not need to read the files. Your AI works from the briefing. You answer its questions, then read what it made and change what you do not like.

## How to use it

Pick the first route that works for your AI.

1. **Paste.** Open `FOR-YOUR-AI.md`, copy all of it and paste it as the first message of a new chat. Add: "Please follow this briefing with me. Start by telling me what you can and cannot do."
2. **Upload.** If your AI accepts files, upload `FOR-YOUR-AI.md` and write the same sentence.
3. **Link.** If your AI can open web addresses, give it the address of `FOR-YOUR-AI.md` in this repository and write the same sentence. Many AIs cannot open links, so route 1 is the safe choice.

Plan for about an hour. You can stop and resume.

## Who this is for

People who use an AI for work or life, are not technical, and are tired of re-explaining themselves. If you use your AI a few times a month for one-off questions, you do not need this. A few saved preferences are enough.

## What to check yourself

- **Permissions.** Your AI can only touch what the apps you connected allow. Check those settings. A rule in a file is advice to your AI, not a lock.
- **What it wrote.** Read the map and the working agreement. Change anything you disagree with.
- **Secrets.** Never put passwords, card numbers, bank account numbers or government ID numbers in these files. See `guides/04-keep-it-safe.md`.

## What this does not do

It does not make your AI smarter. The AI is the same. What changes is that it has notes to read and you can see and correct them.

Nobody has measured a gain from this for a personal workspace, and I have not either. The method comes from a research paper and from practitioners, and the evidence is informal. I have used the briefing as Claude, with one person. It is untested on other AIs and on other people. My own view of what holds up and what I doubt is in `method-room/what-i-took-away.md`.

## What is in this repository

| Path | What it is |
| --- | --- |
| `FOR-YOUR-AI.md` | The briefing you give your AI |
| `templates/` | Blank map, room page, working agreement, handoff page, debates log and archive log |
| `guides/` | Four short guides for you, in plain language |
| `examples/` | A made-up example of a finished workspace |
| `method-room/` | My notes on the method: what I took away, principles, limits, open debates, sources, what other AIs offer, related projects and lesson notes on 52 videos |

## Where this comes from

The folder method behind this kit is the Interpretable Context Methodology (ICM) by Jake Van Clief and David McDermott (paper: arXiv 2603.16021). This repository is an independent adaptation. The ICM authors did not make, check or endorse it. `method-room/what-i-changed.md` lists where I differ from them.

I read the paper, seven of the authors' public repositories and the auto-generated captions of 52 of the 98 videos on Jake Van Clief's channel. I did not watch the videos, I did not join his community, and I did not check any claim about income, clients or results. His sources are the reason this exists, and he also sells courses and a platform, so I read his claims with that in mind.

## Related projects

I cloned and read most of the first two. I know the others only from their public pages.

- [Interpretable-Context-Methodology](https://github.com/RinDig/Interpretable-Context-Methodology) and [icm-architect](https://github.com/RinDig/icm-architect): the authors' own repositories. They are aimed at people using a code tool.
- [icm-field-guide](https://github.com/jonathanmalkin/icm-field-guide): an unofficial decision aid that asks whether a job should use ICM at all.
- [clief-notes-index](https://github.com/FiSimply/clief-notes-index): a community index of tools shared in the author's community.

`method-room/related-projects.md` has more.

## Licence

MIT. See `LICENSE`. The notes in `method-room/` summarise other people's work in my own words. The sources keep their own licences.
