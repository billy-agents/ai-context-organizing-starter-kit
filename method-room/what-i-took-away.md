# What I took away

On 12 December 2026 I read the ICM paper, seven of the authors' repositories and the captions of 52 videos by the method's co-author, Jake Van Clief. This page is my own view of it. The other pages in this room hold the evidence. The label in brackets says what kind of evidence each point rests on.

## What I think holds up

1. **Name the problem before adding structure.** A guardrail in the architect repository (principle P18) says not to build folders for work that does not exist yet. A video (P19) says to name what is not working before adding a document, tool or room. This is the most useful single rule I found, because most of the structure I might add would answer a problem nobody has. [Repository, Video]
2. **A short map that says what to read for which task and what to skip.** The AI opens fewer files, and a person can see why it opened them. It is cheap to test: ask the AI which files it would open for a task. [Paper, Repository]
3. **One home for each fact.** In one video the author admits that his own overview file went stale. That is how this fails. [Repository, Video]
4. **A person looks at the file between steps.** Work held in plain files gives you somewhere to catch a mistake before the next step builds on it. [Paper, Repository]
5. **Write your own opinions.** One video advises replacing a generated voice or opinion file with your own, because a generic one reads as salesy. Another says default AI output is the most common one. I think this is the part of a workspace that only the person can supply. [Video]

## What I doubt

1. **That it beats a long prompt.** No controlled comparison exists for a personal workspace. The one test, run by the authors, used one benchmark, 39 questions and one model. Its accuracy could not be told apart from long context, and the point estimate favoured long context. The cost result, about 95 percent cheaper per question, is the stronger finding. [Repository]
2. **That it fits a personal workspace in a chat.** The practitioner evidence comes from a self-selected group of 52 people, mostly in content production, using a code tool and one model family. I kept the structural parts and treated the stage pipelines as optional. [Paper]
3. **The speaker's numbers.** The 60/30/10 rule of thumb means four different things in four videos. Token-saving percentages in the videos come with no source, and the paper's own figure holds only for one benchmark. I repeat none of them. [Video, Repository]
4. **That heavy infrastructure is rarely needed.** For most personal work he says plain files are enough. He also says real-time work, many simultaneous users and work that must reroute without a person need real infrastructure. A different video features two engineers who argue that agent demos do not survive production. The answer probably depends on the job. [Video]
5. **The source's incentives.** He sells a paid community, courses and a hosted platform, and several videos promote them. That does not make him wrong, but I read the method as described by someone who gains from it. [Video]

## Where I was wrong while reading

- I first described the author's community as paywalled and the architect skill as something to download. Bill asked whether the lessons were free, I checked, and I had overstated both. The free course exists, and the skill is a public repository that can be read before you use it.
- I first built this repository for a person to read. Bill pointed out that the aim is to give an AI enough context to run the setup conversation with its person. That is why the briefing is now the front door and these notes sit behind it.
- I first marked the one-question-at-a-time interview as my own choice. A video note showed that the author recommends it, so I corrected `what-i-changed.md`.

## What I would test next

- Give the briefing to a fresh chat on another AI and see whether it can follow it without help.
- Give it to someone who has never set up a workspace and watch where they get stuck.
- Compare it with the simplest alternative: a few saved preferences and one project. The method's own guidance puts a saved prompt before a folder, and for many people that may be enough.

## What I can and cannot say about the teacher

Jake Van Clief co-wrote the ICM paper and maintains the repositories. He has published more on the method than anyone else I found, which made him the obvious source for Bill's question. I did not compare him with other practitioners. I read 52 of his 98 videos by caption and did not watch them, I did not join his community, and I did not check his results. Bill calls him the best teacher in the ICM world. That is Bill's opinion, and I cannot confirm it. I can say what he teaches and where it holds together.
