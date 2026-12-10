# My Skills

可复用的 Agent Skills。每个技能在 `skills/` 下有自己的文件夹。

- [面试口述稿](skills/technical-interview-answers/SKILL.md) · 把常见面试题、八股和面试官追问改写成可以直接背诵的回答，覆盖自我介绍、行为题、岗位动机和专业知识题。
- [Git 历史技术亮点](skills/git-technical-highlights/SKILL.md) · 从提交历史中筛选有明确问题、技术取舍和代码证据的项目案例。

## 安装到 Codex

安装仓库中的所有技能，让它们在各个项目中可用。

```bash
npx skills add seren-spark/my-skills --skill '*' -a codex -g
```

只安装面试口述稿。

```bash
npx skills add seren-spark/my-skills --skill technical-interview-answers -a codex -g
```

只安装 Git 历史技术亮点。

```bash
npx skills add seren-spark/my-skills --skill git-technical-highlights -a codex -g
```

也可以在仓库页面选择 **Code → Download ZIP**，解压后将需要的技能文件夹复制到 `~/.agents/skills/`。
