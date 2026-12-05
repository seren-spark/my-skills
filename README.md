# My Skills

可复用的 Agent Skills。每个技能在 `skills/` 下有自己的文件夹。

- [中文技术面试答法](skills/technical-interview-answers/SKILL.md) · 用可直接口述的方式整理原理题、项目题、排查题和面试追问。

## 安装到 Codex

安装仓库中的所有技能，让它们在各个项目中可用。

```bash
npx skills add seren-spark/my-skills --skill '*' -a codex -g
```

只安装中文技术面试答法。

```bash
npx skills add seren-spark/my-skills --skill technical-interview-answers -a codex -g
```

也可以在仓库页面选择 **Code → Download ZIP**，解压后将需要的技能文件夹复制到 `~/.agents/skills/`。
