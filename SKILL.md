---
name: copy2obsidian
description: Save a user-selected span of a long ChatGPT or Claude conversation as a titled Markdown note in an Obsidian folder, and make focused follow-up edits to that existing note. Use when the user gives start/end phrases, asks to archive part of a conversation in Obsidian, or asks to revise a previously saved Obsidian note.
---

# Save and update selected conversation notes

Use this workflow when the user wants to preserve part of a conversation or continue editing a saved note.

## Extract a selected span

1. Use the conversation text available in the current context. Interpret “from ‘A’ to ‘B’” as including both boundary phrases and all intervening messages, in their original order.
2. Locate the exact start and end anchors. If either anchor is missing, appears more than once in a way that makes the intended span unclear, or the required earlier conversation is not available, ask the user to paste or attach the relevant source. Never invent missing text or silently substitute a nearby passage.
3. Preserve the selected wording and speaker turns. Fix formatting only when needed for readable Markdown; do not summarize or rewrite the excerpt unless the user asks.

## Prepare the note

1. Create a concise, descriptive title based on the selected content. Use the user's title if they provide one. Keep the title as the note's H1 and use a filesystem-safe version for the `.md` filename.
2. Preserve the excerpt under a heading such as `## 对话摘录`. Add only useful metadata, for example:

   ```yaml
   ---
   title: "标题"
   created: YYYY-MM-DD
   source: ChatGPT
   tags: []
   ---
   ```

   Set `source` to `Claude` or the relevant assistant when known. Use the current date. Omit uncertain metadata rather than guessing.
3. Keep the original excerpt as the main content. Add a short summary or follow-up section only if requested or clearly useful; label assistant-written summaries so they are distinct from verbatim source text.

## Resolve the Obsidian destination and save

1. Reuse a vault folder path already supplied in the current conversation or otherwise available in reliable user context. If none is available, ask for the absolute path to the destination folder in the Obsidian vault before saving.
2. Write the `.md` file inside that folder. Do not claim success until the file exists at the requested path and the saved content has been checked.
3. If the path is inaccessible in the current environment, explain that the assistant cannot reach that folder here. Ask the user to make the vault available or provide an uploadable note; do not silently save to a different location.
4. If a file with the proposed name already exists, read it first. For a new excerpt, avoid overwriting it: choose a distinct filename or ask whether the user wants to append it. Overwrite only when the user explicitly asks.
5. After saving, report the title and exact path, and briefly identify the saved span so the user can confirm it.

## Edit a previously saved note

1. When the user asks for a later change, identify the existing note by the supplied path or by searching the previously established Obsidian folder for its title. If the note or folder cannot be located, ask the user to provide the path or attach the current note.
2. Read the current note before editing. Apply only the requested changes, preserve unrelated content and frontmatter, and keep the same file unless the user requests a move or rename.
3. If the requested change adds another conversation excerpt, follow the extraction rules above and place it in a clearly titled section. Avoid duplicate sections or repeated text.
4. Save the updated Markdown to the same file, confirm the write, and report what changed.

## Cross-assistant use

Keep the note as ordinary UTF-8 Markdown so it can be edited by ChatGPT, Claude, Obsidian, or another Markdown editor. A local file path works only when the assistant environment has access to that folder. If it does not, ask the user to upload the note or provide its text, then return the revised Markdown for the user to place back in the vault. Do not imply that this skill is automatically installed in another assistant.
