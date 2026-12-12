# Principles

Each principle says what it is and where it comes from. Evidence labels are explained in `README.md`.

| ID | Principle | What it says | Evidence |
| --- | --- | --- | --- |
| P1 | Folder structure is the architecture | Numbered folders set the order. The folder hierarchy decides what context the AI sees. Plain files hold the state. | Paper |
| P2 | Load context in layers | An always-loaded entry file, workspace routing, a contract for each stage, stable reference and working files. The AI loads only what the task needs. See `layers.md`. | Paper, repository |
| P3 | Routing files route and hold no content | A CONTEXT page lists files and rules. Routing pages stay under about 80 lines and reference files under about 200. | Repository |
| P4 | One home for each fact | A fact lives in one file. Other files link to it. | Repository |
| P5 | References run one way | Stages do not depend on each other in a circle. | Repository |
| P6 | Say what not to load | Each routing page lists what the AI should leave closed. | Repository |
| P7 | Human review gates | Each stage writes a file that a person can open and edit before the next stage runs. | Paper, repository |
| P8 | One workspace for each mental mode | Work that needs different thinking gets its own workspace. | Secondhand (a folder organisation guide by the author, not read) |
| P9 | Walk test | An AI with no memory opens the top folder, finds its way, acts and reports status using only the files. If it cannot, fix the structure until it can. | Repository |
| P10 | Restructure with approval | Read every file, sort each by role, show a migration map, wait for approval, move the files, then check the result. | Repository |
| P11 | Choose the smallest form that carries the job | Forms include pipeline, record library, knowledge bundle, context map and system map. A saved prompt comes before a folder, and a folder before an agent. | Repository |
| P12 | Plain files that any tool can read | Workspaces are plain folders that can be copied, zipped and version-controlled. | Repository |
| P13 | Checkpoints and audits in creative stages | Creative stages need at least one checkpoint and an audit section. | Repository |
| P14 | Load only the named section of a reference file | Stages open the named sections of a reference file, not the whole file. | Repository |
| P15 | One flat questionnaire for onboarding | Ask one complete set of system-level questions, with a default for each, and never ask again. | Repository |
| P16 | Check in a fresh context | The context that wrote the work never grades it. The check ends in one word, SHIP or FIX. | Repository |
| P17 | Mark assumptions and keep corrections as proposed rules | Mark every default the AI chose as assumed until you confirm it. A correction becomes one proposed rule that you keep or cut. | Repository |
| P18 | Do not over-structure | Climb from chat to a saved prompt to folders only when the lower step is repeating. Do not build folders for work that does not exist yet. | Repository |
| P19 | Name the bottleneck before adding structure | Before adding a document, tool or room, name what is not working. | Video |

## Where the authors' own tools disagree

Some numbers moved between the authors' tools within a few months. The token budget for one step is about 8,000 in one tool and about 4,000 in another. The entry file is named AGENTS.md in some and CLAUDE.md in others. Treat the figures as rules of thumb, not standards. See `limits.md`.
