# LEGO World Expander

**English** · [简体中文](README.zh-CN.md)　|　[Design and Build Prompt v1.1](WORLD-EXPANDER-PROMPT.md)

[Download the Codex skill](dist/lego-world-expander.zip?raw=true) · [Install and use](#codex-skill) · [Skill source](skills/lego-world-expander/SKILL.md) · [Contribute](CONTRIBUTING.md#english) · [Share a build or idea](https://github.com/SHAO-0506/LEGO-World-Expander/issues/new/choose)

Keep one set intact. Take another apart. What could you build next door?

## Hammerbrook · A waterwheel for the Medieval Blacksmith

**V3 building instructions**　[Download in English (PDF)](examples/hammerbrook/v3/instructions/Hammerbrook-V3-EN.pdf?raw=true) · [下载中文版（PDF）](examples/hammerbrook/v3/instructions/Hammerbrook-V3-ZH.pdf?raw=true) · [Preview step 55](examples/hammerbrook/v3/instructions/step-055-EN.png)

![Hammerbrook V3: the workshop, stream and yard beside the original Medieval Blacksmith](examples/hammerbrook/v3/overall.png)

The **21325 Medieval Blacksmith** stays intact. The walls and blue roofs of **31120 Medieval Castle** become a waterside workshop. A footbridge connects it to the forge. Out front, the smith has a place to stack firewood, lay down tools and stop for supper.

**804 expansion pieces · 186 steps · 14 chapters · 199 pages per language.** The guide covers the expansion only. Start on page 5 for a new build, or turn to page 4 if you already have V2. The scene layout is on page 191 and the parts list starts on page 194.

| V1 · Workshop | V2 · Stream and banks | V3 · Woodshed and yard |
| --- | --- | --- |
| ![First workshop and waterwheel](examples/hammerbrook/v1/mill.png) | ![Expanded watercourse and banks](examples/hammerbrook/v2/mill.png) | ![V3 workshop, waterwheel, stream, woodshed and yard](examples/hammerbrook/v3/mill.png) |
| 537 pieces | 718 pieces | 804 pieces |

[Compare V1–V3 and get the models](examples/hammerbrook/README.md) · [Open the step-by-step LDraw file](examples/hammerbrook/v3/instructions/V3-steps.mpd)

> **Before you build:** This is a digital test build. Test-fit the window grilles, wheel and roof before pressing them into place. The finished structure has not been physically verified.

## Codex Skill

Download the [LEGO World Expander ZIP](dist/lego-world-expander.zip?raw=true). Place the enclosed `lego-world-expander` folder in your project's `.agents/skills/` directory. Check that the entry point is `.agents/skills/lego-world-expander/SKILL.md`. For use across projects, choose `.agents/skills/` in your home directory instead. Install in just one location.

Try this in Codex. If the skill does not appear in the list, restart Codex.

```text
$lego-world-expander Keep 21310 Old Fishing Store intact and use one 10297 Boutique Hotel as a donor.
Keep the back wall operable. Give me two layouts that connect the front and side. Stop before modeling.
```

The ZIP includes the full v1.1 prompt and license notice. Concept planning works independently. Model libraries, inventories and CAD tools are separate. Actual part usage and connections still need verification.

## Try it with your own sets

For a full scene, v1.1 starts at a feature of the original model and carries the scenery around it. A path might turn from the front steps into a side yard while leaving the entrance clear.

Give the full [English prompt v1.1](WORLD-EXPANDER-PROMPT.md) to an AI assistant. Name the set to keep and the parts you can use. Photos, digital models and an inventory help when you move from ideas to a model.

```text
Keep: 21325 Medieval Blacksmith. Leave the building intact.
Donor: One 31120 Medieval Castle, excluding spare parts.
Goal: Show how the smith works and lives beside a stream.
Start with design options. Wait for my choice before modeling.
```

Review the model from several angles and check the remaining parts. After each round, choose whether to revise the design or ask for building instructions. Modeling requires compatible tools, actual part geometry and inventory data.

## Another build · Tide Bay

[![Tide Bay V3: fishing harbour, net loft and planted shoreline](examples/tide-bay/v3/overview.png)](examples/tide-bay/README.md)

The **21310 Old Fishing Store** keeps its opening back wall. Parts from **10297 Boutique Hotel** build a harbour, a sorting shed and a rocky shore. [Explore all three versions, models and inventories](examples/tide-bay/README.md).

## Creek Bridge Bakery · Two sides of the Tree House

Keep **21318 Tree House** intact and turn 1,066 pieces from **10182 Café Corner** into a bakery by the creek. Cross the bridge to the serving window under the striped awning. Around the back, a stone path leads from the tree house stairs past the picnic table to the woodpile behind the oven.

| Front · Bridge and serving window | Rear · Woodland path and woodpile |
| --- | --- |
| [![Creek Bridge Bakery V3 from the front, with the stone bridge and striped awning](examples/creek-bridge-bakery/v3/front.png)](examples/creek-bridge-bakery/v3/front.png) | [![Creek Bridge Bakery V3 from the rear, with the path from the stairs to the bakery](examples/creek-bridge-bakery/v3/rear.png)](examples/creek-bridge-bakery/v3/rear.png) |

[Explore the V3 details, expansion model and parts ledger](examples/creek-bridge-bakery/README.md)

## Resources and credits

[Agent instructions](AGENTS.md) · [MOC reference library (65 entries)](MOC-reference-library/README.md) · [Roadmap and limitations](ROADMAP.md)

These examples use LDraw geometry and published donor inventories, not a physical count. Each case study credits the community model used in its renders and lists known limitations. 

The original portions of the prompt, writing, expansion designs, instructions and renders listed in [LICENSE.md](LICENSE.md) are available under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). You may share and adapt them for noncommercial purposes. When sharing, give credit, link to the source and license, and indicate changes. Third-party materials retain their own terms.

Related projects: [LDraw Nova](https://github.com/anteloc/ldraw-nova), [BrickAgent](https://github.com/kulits/BrickAgent), [BrickWright](https://github.com/AvaLovelace1/brickwright), [BrickBuilderMCP](https://github.com/jonx/BrickBuilderMCP) and [LEGO from my bricks](https://github.com/elcodabra/lego-build-inventory). These are research references, not required dependencies.

LEGO is a trademark of the LEGO Group. This independent fan project is not sponsored or endorsed by, or affiliated with, the LEGO Group.
