# Contributing to LEGO World Expander · 参与贡献

[English](#english) · [简体中文](#简体中文)

## English

You can contribute in English or Chinese. A photo of a build, a short description of a problem or a link to a useful technique is enough to start.

| What would you like to do? | What helps most? |
| --- | --- |
| [Report a bug](https://github.com/SHAO-0506/LEGO-World-Expander/issues/new?template=01-bug.yml) | Give the smallest example that shows what went wrong. |
| [Suggest a feature](https://github.com/SHAO-0506/LEGO-World-Expander/issues/new?template=02-feature.yml) | Describe the task and what a good result would look like. |
| [Share a MOC](https://github.com/SHAO-0506/LEGO-World-Expander/issues/new?template=03-showcase.yml) | Show what you kept, what you reused and how the additions fit. |
| [Recommend a reference](https://github.com/SHAO-0506/LEGO-World-Expander/issues/new?template=04-reference.yml) | Link to the original creator and point out one technique worth studying. |

Search [existing issues](https://github.com/SHAO-0506/LEGO-World-Expander/issues) first. Remove private details from screenshots and logs. Sharing a build here does not automatically add it to the library.

### Propose a change

1. Fork the repository and create a branch from `main`. For a small correction, you can edit the file on GitHub.
2. Keep each change focused. For documentation, check links and update the matching translation where relevant. Contributions in just one language are welcome.
3. Open a pull request against `SHAO-0506/LEGO-World-Expander:main`. Explain the change and what you tested. Link a related issue if one exists.

### What to check

- **Prompt or Skill** — Try the same input before and after the change. For example, keep the rear wall of 21310 operable on a shallow shelf. Show how the suggested layout handles clearance. Flag any difference between the [main prompt](WORLD-EXPANDER-PROMPT.md) and the [bundled copy](skills/lego-world-expander/references/WORLD-EXPANDER-PROMPT.md). Maintainers can update the ZIP at release time.
- **Models or instructions** — Identify the subject, donors and exclusions. Separate estimates, inventory checks, digital checks and physical tests. Mention anything you could not verify.
- **References** — For a catalog edit, check the [library](MOC-reference-library/README.md), both catalogs and any local model paths. Credit creators and include source links. Only upload files you have permission to share. When in doubt, send the original link. See the [license and exclusions](LICENSE.md).

## 简体中文

欢迎用中文或英文参与。分享一张拼搭照片、描述一个问题，或推荐一种拼搭技法，都可以从 Issue 开始。

| 想做什么？ | 可以提供什么？ |
| --- | --- |
| [反馈问题](https://github.com/SHAO-0506/LEGO-World-Expander/issues/new?template=01-bug.yml) | 用能复现问题的最简单例子说明哪里出错了。 |
| [建议功能](https://github.com/SHAO-0506/LEGO-World-Expander/issues/new?template=02-feature.yml) | 说说你想完成什么，以及理想的结果。 |
| [分享 MOC 作品](https://github.com/SHAO-0506/LEGO-World-Expander/issues/new?template=03-showcase.yml) | 介绍保留了什么、拆用了什么，以及新旧场景如何衔接。 |
| [推荐参考模型](https://github.com/SHAO-0506/LEGO-World-Expander/issues/new?template=04-reference.yml) | 附上原作者的作品链接，指出值得研究的技法。 |

提交前可以先[搜索已有讨论](https://github.com/SHAO-0506/LEGO-World-Expander/issues)。截图和日志请隐去个人信息。分享作品后，作品不会自动收录进参考库。

### 如何提交修改

1. Fork 仓库，从 `main` 新建分支。改错字等小修改也可以直接在 GitHub 网页编辑。
2. 每次集中解决一个问题。修改文档时检查链接，方便的话同步另一种语言的版本。只提交一种语言也欢迎。
3. 向 `SHAO-0506/LEGO-World-Expander:main` 发起 Pull Request，说明改动和验证结果。有相关 Issue 时附上链接。

### 按改动类型检查

- **Prompt 或 Skill** — 用同一输入对比修改前后的结果。例如，要求 21310 放在浅书架上且后墙可以打开，观察方案如何预留空间。[主提示词](WORLD-EXPANDER-PROMPT.md)与 [Skill 内置版本](skills/lego-world-expander/references/WORLD-EXPANDER-PROMPT.md)如有差异，请在 PR 中注明。维护者可在发布时更新 ZIP。
- **模型或说明书** — 写明主套组、供件套组及排除的零件。分清估算、库存核对、数字检查和实物试拼，说明尚未验证的部分。
- **参考资料** — 修改条目时，检查[参考库](MOC-reference-library/README.zh-CN.md)、中英文目录和本地模型路径。注明作者和原始链接，只上传有权分享的文件。拿不准时，提供原作链接即可。详见[使用许可及排除项](LICENSE.md)。
