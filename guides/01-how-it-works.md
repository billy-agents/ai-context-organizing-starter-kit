# How it works

## The problem

An AI assistant starts most chats knowing little about you. If you paste everything it might need, the important parts get lost among the rest, and you repeat yourself every time.

## The idea

Keep your context in a small number of files, arranged so that the AI reads only what a task needs.

1. **Entry point.** One short thing the AI reads at the start of any piece of work. In a chat with saved notes, it is a note that says "open the Map". In a tool that reads a folder, it is a file at the top of the folder.
2. **The map.** A short page listing your rooms and when to open each.
3. **A room page.** A short page for each room, called CONTEXT: what the room is for, which files to read first, what to leave closed, and the rules.
4. **The files.** Documents, spreadsheets and drafts.

The AI reads the entry point, then the map, then one room page, then only the files that page names.

## What a room is

A room is a folder for one kind of work that needs a different way of thinking, for example looking for a job, running a small business or planning trips. Work that needs different thinking gets a different room. This is the part of the method with the weakest support. See `method-room/debates.md`, question D1.

## The rules that make it work

- A room page routes. It does not hold content. Keep it under about 80 lines.
- Each fact has one home. Other files link to it.
- Links run one way. Rooms do not depend on each other.
- You review. The AI drafts and you decide.
- Nothing is deleted. Obsolete files move to an archive folder and each move is logged.

## What it does not do

It does not make your AI smarter. It gives the AI a place to look and gives you a way to see and correct what it knows.

There is no measured gain from this kit for personal use. The published tests of the underlying method are by its own authors, on other tasks. See `method-room/limits.md`.
