# copy2obsidian

Save part of a conversation as an Obsidian note, then keep editing the same Markdown file with Codex or Claude Code.

## English Instruction

1. **Install the skill.** Send this prompt to each assistant you want to use:

   > Install the personal skill from https://github.com/sqhuang0103/copy2obsidian.

2. **Save an excerpt.** In the original conversation, quote the first and last phrases and give the path to a vault folder your assistant can write to. Replace the phrases and path in this example with your own:

   > Save everything from “What should we measure?” through “Use the same metric for both groups.” to `/Users/me/Notes/Research`.

   Both phrases are included. The skill preserves the wording and speaker order, chooses a title, and returns the path to the saved `.md` file. If you leave out the folder, it asks where to save.

3. **Update the note.** Give either assistant the saved file path and describe the change:

   > Open [saved file path] and append a checklist of the next steps we just discussed.

## 中文使用指南

1. **安装 skill。** 在你想使用的 Codex 或 Claude Code 里发送：

   > 请从 https://github.com/sqhuang0103/copy2obsidian 安装这个个人 skill。

2. **保存一段对话。** 在原对话中，引用想保留的开头和结尾，并提供助手可以写入的 Obsidian 文件夹。把例子里的两句话和路径换成你自己的：

   > 把从“我们要衡量什么？”到“两组使用同一个指标。”的内容保存到 `/Users/me/Notes/Research`。

   摘录包含首尾两句话，保留原文和发言顺序。助手会自动取标题并返回 `.md` 文件路径。如果没给文件夹，它会询问保存位置。

3. **继续修改。** 在任一能访问该文件的助手里，给出笔记路径和修改要求：

   > 打开 [刚才保存的文件路径]，把我们刚讨论的下一步整理成清单，追加到笔记末尾。
