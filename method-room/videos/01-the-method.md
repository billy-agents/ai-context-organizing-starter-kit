# The method: how it works and how to build one

Eleven videos that explain the folder method itself, from the five-minute version to a full free course. In my judgement, the course (`6AzLk2-kWyY`) is the one to watch if you only watch one.

Every note is a lesson note in my own wording, based on the auto-generated captions, not on watching the video. See `README.md` in this folder for how to read them.

## Stop Building AI Agents. Use This Folder System Instead.

23 min. [Watch on YouTube](https://www.youtube.com/watch?v=MkN-ss2Nl10). Published: early 2026, before the paper.

**Covers.** The basic picture. A map file the AI reads every time, a context file for each room, and the workspace where the files sit. The routing table (for this task read these files, skip those) is called the most important part.

**Minute by minute.** 2:01 why one big file fails; 3:01 the blueprint template; 6:06 the three layers; 10:04 what a room's context file holds; 12:04 the routing table; 13:02 a room as a pipeline of stages; 15:00 skills and connectors called from the room page; 17:01 file names that do the work of a database; 19:04 making it your own; 21:07 where the ideas come from.

**Worth testing.**

- Write each route as: for this task read these files, skip those.
- Name files so a plain request can find them (date, version, status).
- Rename the rooms to your own work. The routing stays the same.
- Three layers are enough for most people. The paper has five.

**Left out.** A prediction that everyone will soon talk to their folder by voice, an adoption statistic with no source, and his claim that his own set-up needs no code or database.

## ICM Explained (Folders Over Agents) in Five Minutes

5 min. [Watch on YouTube](https://www.youtube.com/watch?v=dZ8P7zevuGw). Published: about two months before 12 December 2026.

**Covers.** The shortest statement of the argument. Instead of a chain of agents, point one good model at a folder that holds your judgments, prompts and context.

**Minute by minute.** 0:01 why extra agent layers are unnecessary; 1:05 a weekend lecture turned into stages in a folder; 2:07 the file map and a context file in each deeper folder; 3:05 switching to another AI without code changes; 4:07 automate all of it or edit one part by hand.

**Worth testing.**

- Describe how you like a job done, and keep each description as one stage in a folder.
- Try a second AI on the same folder and see whether it finds its way. This is his claim, and it is testable.

**Left out.** His claims that the approach scales better and is easier to audit. The video does not test them.

## Isn't an AI Workspace Just a Folder Structure?

9 min. [Watch on YouTube](https://www.youtube.com/watch?v=n1qE6NU7K_4). Published: not recorded (late 2026).

**Covers.** Five pieces he says every such workspace has, shown on a weekly job that turns a recording of a live session into a finished set of documents.

**Minute by minute.** 0:00 the finished folder and its one-line trigger; the five pieces (a map, one folder per stage, a human check, a folder for what never changes, small scripts for anything with one right answer); 2:02 a new session is a copy of a template; 4:02 helpers that each own one folder; 6:05 how to build your first one; 8:04 his own two files that fell out of step.

**Worth testing.**

- Pick one job you repeat that ends with a person. Have the AI interview you one question at a time: what comes in, what you decide, what goes out, who gets it, where you stop to check. The places where you stop become folders.
- Put the human check where errors enter, so you fix a mistake once and not in six documents.
- When you fix the same thing twice, change the file that caused it.
- Test with a new chat that has no memory. It should find its way from the map and a couple of files.
- Keep each fact in one file. He admits his own overview file went stale.

**Limits he states.** many people on the same step at once, or AI talking back and forth in real time, need real infrastructure. The best fit is one person or a small team doing the same job weekly with a check at each step.

**Note.** This is a source for the "one question at a time" interview in my briefing. See `../what-i-changed.md`.

## Stop Buying Agent Tools. Your Folders Already Do This.

10 min. [Watch on YouTube](https://www.youtube.com/watch?v=KFmnlS9Y3qo). Published: not recorded (2026).

**Covers.** A clip from a live cohort session. A learner built a named agent inside a folder. His answer: agents and sub-agents are one model reading different instructions, and the folder holds the instructions.

**Minute by minute.** 0:05 sub-agents as copies of one model; 2:05 "agent" as a word for a named workflow; 4:06 why he does not yet teach sub-agent set-up; 6:02 token cost of many chats; 8:02 where to put the stopping points.

**Worth testing.**

- Your folder decides how far the AI goes before it stops and talks to you. Choose that on purpose, stage by stage.
- Ask for sub-agents only when the work is independent. Each one costs time and tokens.

**Left out.** A token-saving percentage given with no source.

## Do You Actually Need AI Agents? (Why I Use Folders Instead)

42 min. [Watch on YouTube](https://www.youtube.com/watch?v=m7en7ugujlI). Published: not recorded (2026).

**Covers.** A worked example (an investor deck needs how you build decks, who you are, and who the investors are), the cost of building one agent for each job, and a long history of computing used to argue that plain language is now the programming layer. About half the video is the history.

**Minute by minute.** 0:00 the deck example; 3:56 the old way, one agent per job; 9:22 the minimum tools an AI needs to read a folder; 13:01 how a model predicts, and why a folder about you adds context; 17:10 instructions for each process; 20:47 history of computing (looms to compilers); 40:00 close, he calls it one method among several.

**Worth testing.**

- For a task, list what the AI needs to know about how you work, about you, and about the other party. Keep each in its own folder or page.

**Left out.** The history, which he tells from memory and which the workspace does not need. A training story under an NDA.

## Why Building AI Agents Is (Mostly) a Waste of Time

4 min. [Watch on YouTube](https://www.youtube.com/watch?v=JPJ0gbCUSQk). Published: October 2026.

**Covers.** A model needs three kinds of context: instructions, tools and data it can trust. Folders can hold all three, so the folders become the architecture and the AI works out what the task needs.

**Minute by minute.** 0:00 the three kinds of context; 1:00 harnesses that read and write files; 3:00 his reading list (Unix philosophy, a 1962 report by Douglas Engelbart on augmenting human intellect, ordinary software logic).

**Worth testing.** Check whether a job you do needs all three kinds of context written down somewhere.

**Left out.** A claim that building agents is a waste in all but about one case in a hundred.

## You're Automating The Wrong Layer (How 30,000 People Build AI Without Frameworks)

26 min. [Watch on YouTube](https://www.youtube.com/watch?v=956DPSPX4wg). Published: about mid-2026.

**Covers.** A ladder of three layers: chat and copy-paste; saved prompts and skills; skills, prompts and scripts linked in a workflow, with folders and markdown doing what workflow code did before. Structure comes out of conversations.

**Minute by minute.** 0:00 positioning; 3:03 the ladder; 6:00 intent is carried in the conversation; 7:32 a tool, by a co-founder, that extracts goals, constraints and decisions from a chat; 12:03 his voice-and-tone file and research file; 15:04 a client example; 18:05 a demo of voice control of a coding session.

**Worth testing.**

- After a good working conversation, ask the AI to list the goals, constraints, assumptions and decisions in it, and save that as a file. A later one-line request can then bring all of it back.
- The structure you want is already in how you talk through the job.

**Left out.** Community and user figures, token-reduction percentages, client results, and the claim that a team becomes the vendor.

## How I Run Creative, Software, and Business Work as One System (AI memory vs Human memory?)

14 min. [Watch on YouTube](https://www.youtube.com/watch?v=hALln9wrrQo). Published: about April or May 2026.

**Covers.** Three ways to give an AI memory (a vector store, a wiki the AI maintains, and the folder system you already have) and why position in a folder works as an address.

**Minute by minute.** 0:00 one folder for all of his work; 2:02 the three bets compared; 4:02 how position works; 6:05 copying a template folder for each client; 8:08 taste stays with the person; 10:06 one structure under three businesses; 12:06 what is still imperfect.

**Worth testing.**

- Let the path (client, project, item) tell the AI what the work is, so nothing has to be searched.
- Copy a template folder for each new client and fill it in, so you do not redesign the system each time.
- Compare any memory method on three things: cost to maintain, speed, and whether a person can still read it.

**Left out.** Delivery-speed comparisons with agencies and the claim that he can compete with firms of 150 people.

## Why I Stopped Building AI Agents and Started Using Claude Cowork

51 min. [Watch on YouTube](https://www.youtube.com/watch?v=0fCQ-4J_jzk). Published: 21 March 2026, the oldest method video I read.

**Covers.** A screen recording of him building a writing-and-scripting workspace in a chat product's folder mode, starting from an empty folder. Of the sources I read, this is the nearest to what this kit does.

**Minute by minute.** 0:00 plan the working space before working in it; 4:06 the entry file; 12:01 read the AI's visible reasoning; 16:00 files that keep a fresh session in line with your voice; 20:02 feeding in raw material; 24:02 why he does not build his own agent stack; 28:02 do not accept the AI's structure at face value; 32:01 organise for how you will read and edit; 36:06 scale the person, not replace them; 40:00 splitting a long voice file in three; 48:00 a fresh-chat test.

**Worth testing.**

- Let the AI read your material and ask you questions before it builds any structure. He says his first prompt was wrong for skipping this.
- Keep the entry file small and keep editing it. Remove what the AI does not need.
- Write your own voice description. An AI describing your voice from samples writes it as an AI would.
- Tell the AI when a point is background to understand and not a phrase to repeat, or it will repeat it in every output.
- Split a long file into three: tone and style, formats, and hard constraints it reads every time. He uses roughly 46 to 100 lines per file.
- Test in a fresh chat and tighten the instructions where it read more than it needed.

**Left out.** Opinions on competing with platform vendors.

## How I'd Learn AI From Zero in 2026 (the full free course)

54 min. [Watch on YouTube](https://www.youtube.com/watch?v=6AzLk2-kWyY). Published: 7 October 2026.

**Covers.** His free Foundations course in eleven lessons and three modules. It is the most complete and practical single source I read. The lessons are advice, not measurements.

**Minute by minute.** 0:00 why the course; 1:09 start here (three layers); 4:23 chat; 11:16 skills and projects; 17:28 folders and one agent; 24:38 picking a setup; 27:57 start with the outcome; 32:37 design your folder; 37:26 one model, different jobs; 40:55 stages you can step into; 45:22 turn the steady parts into code; 49:55 keep it useful and hand it on.

**Worth testing.**

- Chat: do one weekly job in chat and write down every correction you make. That list is your first skill.
- Skills: a skill is a short file with a name, what it is for, and plain steps. Make one by having the AI interview you from your corrections, then read it for rules you never said.
- Skill or project: a skill is how you do a kind of job. A project holds the facts about one client. Mixing them makes the skill promise every client the same thing.
- Folders: write the map as a routing table. A short request such as "check my email" works when a skill, an about-me file and an inbox each answer one word of it. Ask the AI to write the map from the folder, then read and fix it.
- Never rely on the map for what must never happen. Use the app's settings for that.
- Pick a setup: count the whole cost, including your time. Test it with one tiny job.
- Outcome first: ask who it is for, what they do next, where the information comes from now, and what breaks and who feels it. Build the smallest thing first.
- Design the folder: three shapes (stages, records, a wiki the AI keeps). Keep method apart from facts. A map that does not fit on one screen is too big. Start with the smallest version.
- One model: a name on a room adds no instructions and no access. Add a second agent only for independent parallel work.
- Stages: each stage leaves one file, and a person looks before the next begins. Use settings for anything that cannot happen without you.
- Steady parts: code is for steps with the same output every time. Test a script against last week's hand-made result.
- Keep it useful: new-chat test, one home for each fact, an archive folder for retired work, and and a hand-over test: if the AI were switched off, could a person still find their way around the files?

**Where this kit uses it.** the map, the routing, the walk test, the archive folder, one home for each fact, and approval before the AI acts.

**Left out.** Figures about a company team's workflows and time savings, and community size.

## Stop Building AI Agents. One Folder Helped Me Make $753,000 in 3 Months

39 min. [Watch on YouTube](https://www.youtube.com/watch?v=KLRIjQHptxo). Published: about 10 December 2026.

**Covers.** Building a brand folder for a company from an empty one, how the AI reads the entry file and then only the room it needs, and running a cohort of about 150 learners from one folder. Part of it promotes his own platform and paid community.

**Minute by minute.** 0:00 what lasts; 2:33 building the folder from a website; 7:33 progressive disclosure; 10:07 the Unix comparison and multiple chats; 12:36 the model goes to the instructions; 15:02 the cohort case; 20:00 portability; 25:03 structure that mirrors how you would work by hand; 27:38 email through a connector; 30:03 questions before structuring a folder; 35:03 humans stay involved.

**Worth testing.**

- Four questions before structuring a folder: in what way am I working, what questions do I ask every day, what information do I need to answer them, and how can I store that simply?
- Keep the entry file small. A bigger one needs a reason.
- "Send that to everyone" works when the folder says who everyone is. Have the AI make drafts that you read.
- Check portability by pointing a second AI at the same folder.

**Left out.** The revenue and cohort figures in the title and description (his own, unverified), the platform pitch and the scale claims.
