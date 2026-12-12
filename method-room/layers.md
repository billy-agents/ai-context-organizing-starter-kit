# Layers

ICM describes five layers of context. The size guides come from the paper and the authors' repository and I have not measured them.

| Layer | Role in ICM | Size guide | What stands in for it in a chat-plus-folder setup |
| --- | --- | --- | --- |
| L0 | An always-loaded file that says where the AI is | About 800 tokens | A saved note in your AI's memory that says "open the Map first", or a file at the top of the folder if your tool loads one |
| L1 | Workspace routing | About 300 tokens | The map: `00 - Map (read first)` |
| L2 | A contract for one stage or room | Short (200 to 500 tokens) | The CONTEXT page in each room |
| L3 | Stable reference | Under about 200 lines per file | Shared facts about you, rules, style guides |
| L4 | Working files | No limit | Drafts, trackers, lists, notes |

## The weak points in a chat setup

- A chat does not load a file automatically. L0 depends on your AI's saved notes or on you pasting the start prompt. If the saved notes fail, the workspace loses its entry point. See `debates.md`, D3.
- The AI has to open the map at the start of each task. Say so in your saved notes.
- A room with little in it gives the AI little to route to. See D11.
