# Digest of the ICM repositories and paper

This is a reading note, not a copy. I wrote it on 12 December 2026 from the public repositories listed in `sources.md`. Each section says how the source was read and what was not read. The sources keep their own licences. Repository text was treated as data and nothing from it was run. Figures are the authors' own and I have not repeated them.

Sections, in order: ICM repository, ICM Architect, Agentless, Cost of remembering, Content-Agent-Routing-Promptbase, pricing-and-clients, lena-reminders.

# Digest: Interpretable-Context-Methodology repository (Jake Van Clief)

Source: github.com/RinDig/Interpretable-Context-Methodology. Licence: MIT. Latest commit seen: 25 Jul 2026 (fix to a README title). Read on 12 Dec 2026 from a full clone.

## How it was read
- Read in full, line by line: README.md, CLAUDE.md, _core/CONVENTIONS.md, _core/placeholder-syntax.md, the four files in _core/templates, and the whole workspace-builder workspace (CLAUDE.md, CONTEXT.md, setup/questionnaire.md, five stage CONTEXT files, conventions-reference.md).
- Not read: the three production workspaces (script-to-animation, course-deck-production, voice-driven-animation), the worked example summary, and the bundled third-party skills (pptx, frontend-design, remotion, elevenlabs, whisper). The first three are examples of the method, not the method.
- Note: the repo holds four workspaces. The README table lists three and omits voice-driven-animation.

## Naming history (matters when citing)
- The method was first called Model Workspace Protocol (MWP). CONVENTIONS.md, CLAUDE.md and the workspace-builder still say MWP. The README says ICM. The README's link to the paper is a placeholder.
- The arXiv abstract page still shows the MWP name. Version 2 uses ICM. So the paper, the repo and the skill use different names for one method.

## What the repo says
- Core claim: for sequential workflows with human review at each step, folder structure can replace a multi-agent framework. One agent reads the right files at the right moment.
- Five design ideas: one stage one job; plain text as the interface; layered context loading; every output is an edit surface; configure the factory, not the product.
- Five layers: L0 always-loaded file (about 800 tokens), L1 workspace routing (about 300), L2 stage contract (200 to 500), L3 stable reference, L4 working artefacts. A stage typically receives 2,000 to 8,000 tokens, against 30,000 to 50,000 for one monolithic prompt (the repo's own estimate, not measured here).
- Stage contract: Inputs table (source, file, section, why), Process (numbered), Outputs. Creative stages add Checkpoints (human steers between steps) and Audit (pass or fail checks before saving).
- The 15 patterns: stage contracts; handoffs through output folders; one-way references; selective section routing; canonical sources; routing files hold no content; tool prerequisites; questionnaire design; bundled skills; specs are contracts; checkpoints; stage audits; value validation; docs over outputs; shared constants.
- Guardrails: CONTEXT files 25 to 80 lines; reference files under 200; lowercase-with-hyphens names; zero-padded stage numbers; no em dashes in the repo; .gitkeep in empty folders.
- Triggers: "setup" runs the questionnaire; "status" scans output folders and draws a pipeline diagram.
- Where it works: sequential, reviewable, repeatable workflows. Where it does not: real-time multi-agent collaboration, high-concurrency serving, automated branching mid-pipeline. The README says so itself.
- MCP is described as complementary: MCP connects tools and data, ICM structures the context a stage receives.
- Workspace-builder: a five-stage ICM workspace whose output is a new workspace (discovery, mapping, scaffolding, questionnaire design, validation). Validation has 13 checks, including broken paths, circular references, orphaned placeholders, routing files carrying content, line counts and naming.
- Questionnaire rules: one flat list, answered in one pass, system-level questions only, derive rather than ask, a default for every question, ask once and never again, and ask for examples of the voice rather than descriptions of it.
- Placeholders: {{NAME}} for variables; {{?SECTION}} blocks may wrap only whole sections.
- Origin: grew out of Jake's content-production repo, Content-Agent-Routing-Promptbase.

# Digest: icm-architect skill (Jake Van Clief)

Source: github.com/RinDig/icm-architect. Licence: MIT. Latest commit seen: 23 Oct 2026 (merge of a pull request named any-harness). Read on 12 Dec 2026 from a full clone. The skill's own text cites the paper as arXiv 2603.16021 (Van Clief and McDermott).

## How it was read
- Read in full: SKILL.md, README.md, references/core.md, references/forms.md, references/system-map.md, references/bundle-from-sources.md, and seven templates (entry, CONTEXT, stage-CONTEXT, questionnaire, context-map-schema, context-map-node, keep-out).
- Not read: five small templates (bundle-schema, claim, concept, object, plan, process, source) and the four Python scripts (index.py, links.py, quotes.py, viz.py). The SKILL.md describes what the scripts do; Claude has not run or inspected them. Nothing from the repo was run.

## What it is
- An Agent Skills skill (an open format that other agents also read) with two modes: Build (from a described process) and Restructure (from an existing folder). The README says it installs in Claude apps by zipping the folder and uploading it under Customize, then Skills, and in other agents (Codex, Gemini CLI, Hermes, Cursor, Copilot) too.
- It claims nothing in a workspace depends on one vendor. This differs from the older repo, which assumes Claude Code throughout.

## The ten invariants
1 One folder, one job. 2 A small, stable entry file (AGENTS.md, under about 60 lines, routes and never holds content). 3 Numbering encodes order. 4 Every working folder has a contract (CONTEXT.md: inputs, process, outputs, check). 5 Factory versus product. 6 Every step ends at a check, by a person, a script or a small model; a check that is not a person writes check.md whose first line is pass or fail. 7 Load only what the step needs (about 8,000 tokens). 8 Plain text, linkable, queryable (markdown plus YAML frontmatter; one home per fact; relative links that resolve). 9 Status lives on disk; generated indexes are rebuilt by script, never hand-edited. 10 Instantiate by copying a template.
- Any invariant may be broken on purpose, with the reason written in the nearest CONTEXT or AGENTS file.

## Three primitives and five forms
- Primitives: sequence, shelf (same-shaped files from one template), catalog (a small file that points down and stores no content).
- Forms: Pipeline; Record library (the unit is a record with a one-line status, new records copied from a template); Knowledge bundle (the product is knowledge, with layers A always-load, B by task, C evidence; a variant built from transcripts checks every quote against its source); Context map (an organisation as a graph; process nodes scored by AI level L0 to L3, frequency, value 1 to 5, pain 1 to 5; value plus pain of 8 or more marks a pilot candidate); System map (a body of work as an edit graph, with live, leftover and ghost items and a change-impact index).
- Forms nest. An Umbrella is one catalog over several pipelines with a shared factory at the root. Expect a U-curve of human editing: heavy at the first stage, light in the middle, heavy at the last.

## Restructure mode (seven steps)
Inventory without moving anything; find the hidden form; classify each file as catalog, contract, factory, product or dead; find what points at each file (including consumers outside the tree, which only the owner knows) before proposing a move; propose a target tree and migration map and wait for approval; migrate by copy, verify, then remove (check case-folded name collisions first); validate with the walk test. Dead files go to an archive folder, never deleted.

## The walk test
A cold agent with no memory opens the root and, within the entry file plus two more reads, says where it is and where to go for the task. Each working folder's contract names exact inputs, job, output and check. Status can be stated from what exists on disk. No routing file carries content. No fact is stored twice. Links resolve (script or by following). One contract plus its inputs stays under about 8,000 tokens. Every broken invariant is explained where it breaks. If a step fails, fix the structure by moving or splitting files, not by adding explanation.

## Guardrails the tool states
- Do not over-structure. The ladder runs: chat, then a saved prompt or skill, then folders and one agent. Climb only when the rung below is genuinely automated and repeating. A workspace for a thing done twice is scaffolding, not architecture.
- Do not create folders for stages that do not exist yet, empty miscellaneous buckets or speculative depth. Three real stages beat seven imagined ones. If the job fits one saved prompt, say so and build nothing.
- Let it harden: fold a stage nobody edits, script a check that never fails, split a contract that keeps growing.
- ICM loses at real-time multi-agent work, high-concurrency serving and automated branching.
- Other rules: method and instance live apart; working sessions end in artefacts, not slides; the entry file is AGENTS.md and a tool that wants another name gets a one-line pointer, never a copy; underscore folders (_shared, _templates, _tools, _meta, _archive) hold workspace machinery.

# Digest: agentless skill (Jake Van Clief)

Source: github.com/RinDig/agentless. Licence: MIT. Latest commit seen: 21 Oct 2026. Read on 12 Dec 2026 from a full clone.

## How it was read
- Read in full: README.md, SKILL.md, the seven templates, and the worked example (App Store reply review: CLAUDE.md, CONTEXT.md, two stage contracts, rules.md, done.md).
- Not read: the example's input, voice and output files (they hold made-up data).
- Its comparison with Agentlas OS rests on Jake's own reading of that project at one commit (704ce1e, 20 Oct 2026). I have not checked Agentlas OS.

## What it is
A short Claude skill (about 225 lines of markdown, no code) that writes "an agent" as a folder of numbered stage folders, shared rules and a final check stage. The model reading the folder is the runtime. It asks two to four questions, picks a shape, writes the folder, then runs a walk test.

## Ideas worth keeping
- Three shapes, chosen by the job. Saved prompt: it runs now and then and needs no second look, so build no folder. Specialist: it repeats and has rules worth keeping, so one work stage plus a check. Team: a person stops to look before the end, so one stage per stop, usually two to four, plus a check.
- Split stages only where a person pauses. A folder is the wrong tool for real-time agent talk, many users on one pipeline, or a system choosing its own path.
- The check runs in a fresh context. The context that wrote the work never grades it. The check tests the result against a short done.md and rules.md and ends in one word, SHIP or FIX; a FIX names the stage to rerun.
- done.md is a list of pass or fail lines. rules.md holds every rule once, in the person's words, with outside rules quoted with a source and the date checked.
- Mark every default the agent chose with "(assumed)" until the person confirms or replaces it. Stale-prone facts (prices, laws, platform rules) are looked up before being written.
- Learning loop: a correction becomes one line under "Proposed" in rules.md; a person keeps or cuts it. Kept lessons move up. The agent changes the shared rules only through that list or when told.
- Run lifecycle: input folder, stages with output folders, status read by listing outputs, a closed run moves to an archive folder named by date. The archive is not created until the first run closes.
- Session route: turn the work just done in a chat into a folder. Report the job, the steps, where the person stopped and what they corrected. Steps become stages, corrections become rules, good outputs become examples. Secrets, private paths and personal data are left out.
- Walk test: from the entry file plus two more files it can say where a run starts and what to do on FIX; every contract names inputs, one job, an output file and one human check; the check can run without opening a work stage; status is readable from the output folders; no rule appears in two files; the entry file, one contract and the every-run files stay under about 4,000 tokens.
- Testing claim: four fresh agents built the example from SKILL.md alone, and each round's failures went back into the templates. Informal, small.
- It cites Agentlas's own numbers (a short instruction pointing at rule files outscoring longer ones with pasted rules). Jake notes that sample was small and written by one author. Treat as secondhand.

## Where Jake's own tools disagree (important for citing numbers)
- Token budget for one step: about 8,000 (icm-architect) against about 4,000 (agentless).
- Entry file size: under about 60 lines (architect), under 60 lines with contracts under about 40 (agentless), CONTEXT under 80 lines (older repo).
- Entry file name: AGENTS.md first with a CLAUDE.md pointer (architect), CLAUDE.md first with an AGENTS.md pointer (agentless), CLAUDE.md only (older repo).
- Stage folder names: 01-name with hyphens (older repo), 01_name with underscores (architect, agentless).
- So these are working rules of thumb that moved between tools within a few months, not fixed standards.

# Digest: cost-of-remembering (Jake Van Clief, David McDermott, Kay Kumar)

Source: github.com/RinDig/cost-of-remembering. Licence: MIT. Paper title: The Cost of Remembering: Filesystem Memory Against Long Context on LongMemEval. Read on 12 Dec 2026 from a full clone (5,177 files, 34 MB; most are run outputs).

## How it was read
- Read in full: README.md, the paper's abstract, introduction (first 38 lines), background, method, results, limitations, conclusion, and the first 38 lines of Next Steps; the first 40 lines of docs/PROVENANCE.md; the first 120 lines of lme-icm/README.md.
- Not read: the rest of Next Steps (multi-writer study, human audit study, longer horizons, small models), the harness code, the run outputs, the saved memories under results/*/brains, the tables and figures (the numbers below come from the paper text, not from re-running anything).
- Nothing was run. The figures are the authors' own, unreplicated by me. They are also not peer reviewed as far as I can tell (the repo carries a BibTeX entry with no venue).

## What it tests
Whether an agent that files each conversation into a folder, using ICM conventions, and later answers questions by walking the folders, can match an agent that reads the whole history in one prompt. Benchmark: LongMemEval (500 questions; the cleaned September 2025 release; about 40 to 60 conversations, roughly 115k tokens, behind each question; this study used 39 questions). Both build and query used Claude Sonnet 5, the mid-tier model.

## Results as the authors report them
- Cost: the file memory read about 5,300 tokens per question against about 184,000 for long context (97.1% fewer), and cost 95.2% less per question. Building one memory cost about $2.46, so it paid back after about seven questions (every one of the 39 histories crossed between 5.7 and 8.7). Seven is arithmetic: the benchmark never asks a second question of one memory.
- Accuracy: long context 34 of 39 (0.872); ICM 29 of 39 (0.744). A McNemar test could not separate them (p = 0.227). The authors say plainly that the point estimate favours long context and call it parity only because the test cannot tell them apart. They describe it as about 13 points of accuracy traded for a 95% cost cut.
- Control: the same agent and tools with no ICM conventions was significantly worse than long context (p = 0.021), but ICM against that unguided agent did not separate (p = 0.125, six discordant questions to one). The authors call the conclusion that the conventions matter "an argument from an asymmetry", not a demonstration. They say about 90 questions would settle it.
- Reversals: the accuracy ordering flipped twice as the sample grew from 5 to 20 to 39 questions. Cost figures moved under 4%. The authors say the cost result and the accuracy result do not deserve equal confidence.
- Marginal cost: filing one more conversation rose about 20% over the first twenty or so and then levelled off. It does not get cheaper; it stops growing because the agent reads a routing file and one branch, never the whole memory.
- Portability: a memory built by Claude and read by GPT-5.5 scored the same as that model on full history, at 96% lower query cost (one model pair, one direction, a smaller subset).
- Where the conventions seemed to matter: questions that need facts assembled across conversations (temporal, knowledge update, multi-session). Samples of 2 to 10 per type, so the authors call it a lead only.

## What the authors say it does not show
One benchmark, one domain (synthetic English chat). The benchmark is near saturation (a stronger model scored 1.00 on a 24-question subset), so accuracy barely discriminates and cost carries the claim. Parity is for about 115k tokens, an easy regime; a harder benchmark (BEAM, Tavakoli 2026) shows long context falling to 0.10 to 0.13 at 10M tokens. Single build model. An LLM judge with about a 3% error floor. Tokens only: no latency, effort, or cost of errors. Silent on the properties ICM exists for: several writers, human audit, hand correction, months-long horizons, hybrid storage. Ingestion happened in one pass, not over real time.

## Cautions when citing
- Do not quote "97% fewer tokens, 95% cheaper" without "on LongMemEval, 39 questions, one model, Sonnet 5, single user, about 115k tokens of history".
- Do not say ICM is as accurate as long context. Say the test could not tell them apart and the point estimate favoured long context.
- Do not say conventions are proven to matter. The authors do not.
- The work is by the method's authors, testing their own method.

# Digest: Content-Agent-Routing-Promptbase (Jake Van Clief)

Source: github.com/RinDig/Content-Agent-Routing-Promptbase. Latest (and only visible, shallow clone) commit: 10 Feb 2026. Read on 12 Dec 2026.

## How it was read
- Read in full: README.md, CLAUDE.md, CONTEXT.md, SYSTEM-ARCHITECTURE.md (lines 1 to 260 of the file), brand-vault/CONTEXT.md and script-lab/CONTEXT.md (first 60 lines each).
- Not read: the other six workspaces' contents, the topic bank, the products files, the animation studio source (Remotion code, 296 files in total). These hold Jake's own content strategy and video code, not method.
- No licence file was seen in the listing. I have not checked the licence, so nothing here is copied beyond short quotes.

## Why it matters
This is the working system the method came from: one person's content operation (brand vault, topic engine, script lab, platform playbook, production rhythm, animation studio) arranged as folders so an agent reads only what a task needs. It predates the paper and the name ICM. Naming here is the older kind: a Layer 0 CLAUDE.md, Layer 1 CONTEXT.md, Layer 2 workspace CONTEXT.md, Layer 3 content files.

## Ideas worth keeping
- Frame: separation of concerns applied to context windows. The context window is working memory, not a filing cabinet; irrelevant material is not neutral but dilutes attention.
- Three layers by job: Layer 0 orients ("where am I", about 800 tokens, always loaded), Layer 1 navigates ("where do I go", about 300 tokens), Layer 2 instructs per workspace (200 to 500 tokens), Layer 3 holds the knowledge, loaded by section.
- Five principles for anyone copying it: map the information first; routing files hold no content; one-way dependencies; route to sections, not just files; write for machines and store for humans (the brand documents explain why, the routing layer holds only what).
- Selective section routing is the highest-leverage pattern by the author's own account (loading about 80 of 174 lines, about 25 of 120).
- A read-only vault of identity and voice that wins any conflict. Useful idea: a stable "who I am" document that other workspaces never edit.
- Warning signs for a routing file that has grown too big: over 80 lines; contains code or "why it works" text; repeats what another routing file holds.
- A routing file is edited only when a file is added, a workflow step changes or a one-way pointer is added.
- Biggest single improvement, as told by the author: specs written as code-like blueprints (fixed timing constants) rather than prose, because prose invites interpretation and blueprints only need translation. This is specific to animation specs; it is not general.
- Token table (about 4,000 tokens to write a script against 15,000 or more without routing) is the author's own estimate, not a measurement.
- History told in the README: version 1 one monolithic file (lasted about two weeks); version 2 split folders with copied information (drift); version 3 routing with canonical sources.

# Digest: pricing-and-clients (Jake Van Clief, for the Lyceum course by Eduba)

Source: github.com/RinDig/pricing-and-clients. Latest commit seen: 1 Nov 2026 (100 files). Read on 12 Dec 2026 from a full clone.

## How it was read
- Read in full: README.md, CLAUDE.md, AGENTS.md, GEMINI.md, CONTEXT.md, _shared/how-to-coach.md, setup/CONTEXT.md, stages 05 and 08 CONTEXT.md, _shared/connectors.md, _shared/decisions/_index.md, the head of _tools/status.py.
- Not read: the other seven stage contracts, the term cards, research notes, the decision paths, the worked examples, the templates, price.py and count.py. Their content is sales method (largely Alex Hormozi's terms, which the README credits), not folder method.
- Licence file not seen in the listing; nothing is copied beyond short quotes.

## What it is
A worked example of the Pipeline form applied to one person's job: nine numbered stages taking someone from "I built something" to "I am on a call and know what to charge". It is the clearest example Jake has published of how a pipeline folder is meant to run with a person, so most of the value here is in how it is coached and checked, not in the pricing advice.

## Ideas worth keeping (method, not sales)
- Entry file: AGENTS.md is the real entry; CLAUDE.md is the one line "@AGENTS.md" and GEMINI.md a one-line pointer to AGENTS.md. So by November 2026 Jake had moved the entry file to AGENTS.md here, matching icm-architect (the older repo and agentless still use CLAUDE.md first).
- A route table keyed on "if X just happened, go to Y, then stop at Z". It tells the agent where to stop, not only where to go.
- Status is read from disk: a stage is done when its output/check.md starts with "pass" or "skipped"; a script (status.py) prints the same list. The agent cannot mark a stage done on its own. The person confirms, and the file records who and when ("pass: date, confirmed by name").
- Factory versus product made literal: _shared and _templates are stable; each stage's output folder is the person's, and .gitignore keeps it out of git.
- A coaching file read once per conversation. It sets who the AI is ("their assistant, not Jake or Eduba staff; never make up something Jake said"), how to run a stage (one question per message; read only the inputs the contract lists), and a short rule list.
- Hard limits written as rules: the AI never sets the price and never sends anything; it writes drafts into the person's drafts folder through a connector (or as files), never uses a send action, even if asked. Every pain point needs a source or the word "guess". Contacts stay private and out of URLs. No automating logins or messaging on LinkedIn.
- Setup is one short conversation that writes a single me file, read back and confirmed before it is written, which every later stage bends to (kind of buyer, tools, time). If a step does not fit, the AI says so and records one line under "How this folder bends for me". Skipped stages are recorded as "skipped: date, why".
- Decision paths: if-then trees for the questions people get stuck on, each ending in a next step. Term cards give one example per kind of buyer.
- A loop: the last stage feeds changes back to earlier stages; the person reruns whichever stage it changes.
- Each stage has two files: CONTEXT.md for the agent (inputs, process, outputs, check) and README.md for the person. Inputs are tagged "Working (this run)" or "Reference (every run)", with a "Do NOT load" line.
- Scripts are optional: without Python, the AI does the same sums by hand and shows the working.
- Honest fit claim in the README: it works with Claude Code, Claude desktop or any AI that can open a folder; in a plain chat the person uploads named files and saves outputs by hand.

# Digest: lena-reminders (Jake Van Clief, Session 4 worked example)

Source: github.com/RinDig/lena-reminders. Latest commit seen: 10 Oct 2026 (9 files). Read on 12 Dec 2026 from a full clone. Licence file not seen.

## How it was read
- Read in full: 2-map.md, 3-step.md, 4-test.md, the-page.md.
- Not read: 1-stuff/clients.csv (made-up client rows), the three reminder emails, drafts.md (the output of the runs). They are example data.

## What it is
The smallest worked example Jake has published: a made-up accounting office (Lena) and a weekly job of drafting reminder emails for clients who have not sent their documents. It shows what the course teaches before any pipeline: one page, one folder of four numbered things, one test log. The page file says it is a made-up example from a course email dated 7 October, and that learners build the whole setup once on it, then again on their own work.

## The four-file shape (this is the unit Jake teaches first)
- the-page: who receives the result; a one-line job ("For X, I turn A and B into C, so that D"); the steps, each tagged rule, lookup or judgment; the one step that costs the most time is circled; the one step AI must never do is named; inputs; "done, in X's words".
- 1-stuff: the raw material (data, past examples of the person's own tone).
- 2-map: what is here; how things are named; what the numbers and blanks mean; what lives somewhere else and how to get it; what must never be read, shared or changed.
- 3-step: who receives the result; what comes in; what to do, in order; what goes out and where it lands; what to do when something is missing or does not add up; what the step must never do.
- 4-test: a log of runs in a fresh chat with only the folder. Each run records what the model asked, and what the person changed in the folder as a result.

## Ideas worth keeping
- Steps are classed as rule, lookup or judgment. The circled step is the one to automate first. The judgment step that sends or commits is kept human. This is a cheap way to score a process, close to icm-architect's value-and-pain scoring but done on a single page.
- The test loop is the method in miniature: run with a fresh chat and only the folder; every question the model asks is a gap in the folder; fix the folder, not the chat. By run 2 the model asked nothing.
- Explicit ambiguity rules in the step: a blank means not checked, so list it under "Not checked yet" and do not draft; a note that says "ask Lena" means stop and ask. The model is told what to do when data does not add up, instead of guessing.
- "Nothing is ever sent" is in both the map and the step.
- The model noticed an inconsistency by itself (a client added to a file that is meant to be a read-only export; a count in the map now wrong). This is the kind of check a fresh-context run catches.
- No stages, no check stage, no entry file, no scripts. It sits on the rung below pipeline.
