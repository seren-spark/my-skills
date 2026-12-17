# My Skills

可复用的 Agent Skills。每个技能在 `skills/` 下有自己的文件夹。

- [面试口述稿](skills/technical-interview-answers/SKILL.md) · 把常见面试题、八股和面试官追问改写成可以直接背诵的回答，覆盖自我介绍、行为题、岗位动机和专业知识题。
- [技术亮点寻找](skills/find-technical-highlights/SKILL.md) · 从提交历史中筛选有明确问题、技术取舍和代码证据的项目案例。
- [实习经历深挖](skills/internship-highlights/SKILL.md) · 从“实习只做了 CRUD”开始，追问业务流程、异常场景和个人贡献，整理成简历要点、面试口述稿和追问答法。

## 安装到 Codex

安装仓库中的所有技能，让它们在各个项目中可用。

```bash
npx skills add seren-spark/my-skills --skill '*' -a codex -g
```

只安装面试口述稿。

```bash
npx skills add seren-spark/my-skills --skill technical-interview-answers -a codex -g
```

只安装「技术亮点寻找」。

```bash
npx skills add seren-spark/my-skills --skill find-technical-highlights -a codex -g
```

只安装「实习经历深挖」。

```bash
npx skills add seren-spark/my-skills --skill internship-highlights -a codex -g
```

试着这样问它。

> 我实习做了文件上传和 OCR 联调，感觉没什么好写的。请用 $internship-highlights 每次追问我一个问题，再把我实际做过的部分整理成一条简历和一段面试口述稿。

也可以在仓库页面选择 **Code → Download ZIP**，解压后将需要的技能文件夹复制到 `~/.agents/skills/`。
