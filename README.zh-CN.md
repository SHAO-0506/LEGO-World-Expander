# LEGO World Expander

[English](README.md) · **简体中文**　|　[设计与拼搭 Prompt v1.1（英文）](WORLD-EXPANDER-PROMPT.md)

[下载 Codex Skill](dist/lego-world-expander.zip?raw=true) · [安装与调用](#codex-skill) · [查看 Skill 源文件](skills/lego-world-expander/SKILL.md) · [贡献指南](CONTRIBUTING.md#简体中文) · [分享作品或建议](https://github.com/SHAO-0506/LEGO-World-Expander/issues/new/choose)

保留一套喜欢的模型，拆开另一套。用手边的砖，能给它添个什么样的邻居？

## Hammerbrook · 溪谷铁锤镇

**V3 拼搭说明书**　[下载中文版（PDF）](examples/hammerbrook/v3/instructions/Hammerbrook-V3-ZH.pdf?raw=true) · [Download in English (PDF)](examples/hammerbrook/v3/instructions/Hammerbrook-V3-EN.pdf?raw=true) · [预览第 55 步](examples/hammerbrook/v3/instructions/step-055-ZH.png)

![溪谷铁锤镇 V3：原版中世纪铁匠铺旁的水轮工坊、溪流和庭院](examples/hammerbrook/v3/overall.png)

**21325 中世纪铁匠铺**原样保留。拆下 **31120 中世纪城堡**的石墙和蓝瓦，在溪边搭起一座水轮工坊，再用一座步桥连到铁匠铺。工坊门前留出一方小院，铁匠可以在这里堆柴、放下工具，坐下来吃顿晚饭。

**扩建用件 804 件，186 步，14 章，中英文各 199 页。** 说明书只包含扩建部分。从零开始拼，请翻到第 5 页；已搭好 V2，直接看第 4 页的升级方法。第 191 页是组合摆位图，第 194 页起是零件总表。

| V1 · 水轮工坊 | V2 · 溪流与驳岸 | V3 · 木料棚和庭院 |
| --- | --- | --- |
| ![初版工坊和水轮](examples/hammerbrook/v1/mill.png) | ![延伸的水道与两岸](examples/hammerbrook/v2/mill.png) | ![V3 水轮工坊、溪流、木料棚和庭院](examples/hammerbrook/v3/mill.png) |
| 537 件 | 718 件 | 804 件 |

[对比三版设计，下载扩建模型](examples/hammerbrook/README.zh-CN.md) · [查看分步 LDraw 文件](examples/hammerbrook/v3/instructions/V3-steps.mpd)

> **拼搭前请注意：** 这是数字试拼版，尚未完成实物验证。窗格、水轮和屋顶请先试装，遇到阻力不要强压。

## Codex Skill

下载 [LEGO World Expander 安装包](dist/lego-world-expander.zip?raw=true)，将 ZIP 中的 `lego-world-expander` 文件夹放到项目的 `.agents/skills/` 下。确认入口位于 `.agents/skills/lego-world-expander/SKILL.md`。若希望在所有项目中使用，可改放到用户主目录的 `.agents/skills/` 下。选择一处安装即可。

在 Codex 中输入以下示例。若列表中尚未出现这个 Skill，重启 Codex 后再试。

```text
$lego-world-expander 保留 21310 老渔具店，用一套 10297 精品酒店扩建。
后墙要能打开。给我两个布局，说明从正面到侧面如何衔接，先别建模。
```

安装包内含完整的 v1.1 提示词和许可说明。构思方案可独立进行。模型库、零件库存和建模工具需另备，实际用件与连接仍需核验。

## 用自己的套装试一试

v1.1 默认让扩建场景沿着主套组展开。比如，从门前台阶引出一条小路，绕过墙角通向侧院，让主体融入周围环境，同时留出进门的空间。

将完整的 [v1.1 英文 Prompt](WORLD-EXPANDER-PROMPT.md) 交给 AI 助手，告诉它想保留哪套模型、哪些砖可以拆用。进入建模阶段时，照片、数字模型和库存清单都能帮上忙。

```text
保留：21325 中世纪铁匠铺，主体不拆。
供件：一套 31120 中世纪城堡，不计备用件。
目标：让人看到铁匠在溪边工作和生活的场景。
先给我几个设计方向，等我选定后再建模。
```

从几个角度查看模型，再核对剩余零件。每轮设计结束后，可以选择继续调整，或让助手制作说明书。数字建模需要兼容的工具、真实零件几何和库存数据。

## 更多案例 · Tide Bay 潮汐湾

[![潮汐湾 V3：渔港、渔网仓和长满草木的海岸](examples/tide-bay/v3/overview.png)](examples/tide-bay/README.zh-CN.md)

保留 **21310 老渔具店**和可开启的后墙，用 **10297 精品酒店**的零件搭出港口、分拣棚和岩岸。[查看潮汐湾三个版本的设计、模型和用件清单](examples/tide-bay/README.zh-CN.md)。

## 溪桥烘焙屋 · 树屋的两面

保留 **21318 树屋**，用 **10182 街角咖啡馆**的 1,066 件砖，在溪边搭一间烘焙屋。正面过桥就能到黄白雨篷下的取餐窗。转到背面，沿树屋楼梯下的石径走，绕过野餐桌，便是炉墙下的柴堆。

| 正面 · 溪桥与取餐窗 | 背面 · 林间小径与柴堆 |
| --- | --- |
| [![溪桥烘焙屋 V3 正面，石桥连接溪岸和烘焙屋](examples/creek-bridge-bakery/v3/front.png)](examples/creek-bridge-bakery/v3/front.png) | [![溪桥烘焙屋 V3 背面，石径从树屋楼梯延伸到炉后](examples/creek-bridge-bakery/v3/rear.png)](examples/creek-bridge-bakery/v3/rear.png) |

[查看 V3 近景、扩建模型与用件清单](examples/creek-bridge-bakery/README.zh-CN.md)

## 资料与署名

[助手使用规则](AGENTS.md) · [拼搭技法参考库（65 条）](MOC-reference-library/README.zh-CN.md) · [研究计划和已知限制](ROADMAP.md)

案例使用 LDraw 零件几何和公开套装库存，不代表实物清点结果。各案例页列出了渲染所用社区模型的作者、来源和已知限制。

[使用许可](LICENSE.md)列出的原创 Prompt、文字、扩建设计、说明书及效果图中的原创部分采用 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.zh-hans)，允许署名后非商业分享与改编，分享时请注明修改并附上来源和许可链接。第三方内容沿用各自的许可。

相关研究项目：[LDraw Nova](https://github.com/anteloc/ldraw-nova)、[BrickAgent](https://github.com/kulits/BrickAgent)、[BrickWright](https://github.com/AvaLovelace1/brickwright)、[BrickBuilderMCP](https://github.com/jonx/BrickBuilderMCP) 和 [LEGO from my bricks](https://github.com/elcodabra/lego-build-inventory)。这些项目供研究参考，并非必装依赖。

LEGO 是乐高集团的商标。本项目由爱好者独立开展，与乐高集团无隶属关系，未获其赞助或背书。
