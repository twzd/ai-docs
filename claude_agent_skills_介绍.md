# Claude Agent Skills：让 AI 学会你的专属工作流

## 什么是 Skills？

简单说，Skills 就是给 Claude 写"说明书"的 Markdown 文件。

你把工作经验写成文档，Claude 读完后就会按你的方式干活。比如：PR 审查规范、Git 提交信息格式、数据库查询模式——这些原本需要反复沟通的规则，写成 Skill 一次配置，永久生效。

**关键区别**：Skills 是**自动触发**的。你不用记命令，也不用手动调用，Claude 会根据你的请求自动匹配相关 Skill。你只需要自然地提问，剩下的交给它。

## 三步创建你的第一个 Skill

**第一步：创建目录**

在个人 Skills 文件夹创建目录：

```bash
mkdir -p ~/.claude/skills/explaining-code
```

**第二步：写 SKILL.md**

每个 Skill 需要一个 `SKILL.md` 文件，开头是 YAML 元数据，后面是具体指令：

```yaml
---
name: explaining-code
description: 用图表和类比解释代码。用户问"这个怎么工作"时使用
---

解释代码时，始终包含：
1. **生活类比**：用日常事物打比方
2. **画图**：用 ASCII 艺术展示流程
3. **逐步讲解**：每一步发生了什么
4. **避坑提醒**：常见错误是什么
```

`description` 字段最重要——Claude 靠它判断何时使用这个 Skill。描述要具体，包含触发关键词。

**第三步：测试**

创建后自动生效。问 Claude "这段代码怎么工作？"，它会自动应用你的 Skill。

## Skills vs 其他定制方式

Claude Code 有多种自定义方式，关键区别在于**何时运行**：

| 方式 | 何时运行 | 适用场景 |
|------|----------|----------|
| **Skills** | Claude 自动选择 | 专业知识传递（PR 规范、代码风格） |
| **Slash 命令** | 你输入 `/command` | 重复性任务（`/deploy staging`） |
| **CLAUDE.md** | 每次对话加载 | 项目级配置（TypeScript 严格模式） |
| **Subagents** | Claude 委派或你显式调用 | 隔离上下文或不同工具集 |

**记住这个原则**：要"专业知识"用 Skills，要"快捷操作"用 Slash 命令。

## 进阶技巧

**多文件组织**：把参考文档、示例代码放单独文件，`SKILL.md` 只保留核心指令。Claude 需要时才加载额外文件，节省上下文。

**限制工具权限**：用 `allowed-tools` 字段指定 Skill 能用的工具。只读 Skill 就限制为 `Read`、`Grep`、`Glob`。

**Fork 模式**：设置 `context: fork` 让 Skill 在独立子进程运行，复杂操作不会污染主对话。

**打包脚本**：Utility scripts 可以直接执行不读内容，输出才占用 token。适合复杂验证逻辑。

## 一句话总结

Skills 把你的最佳实践打包成 Claude 自动调用的"技能包"。写一次，处处生效。
