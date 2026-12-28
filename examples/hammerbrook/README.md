# Hammerbrook · The blacksmith’s yard

[简体中文](README.zh-CN.md) · [LEGO World Expander](../../README.md)

**V3 building instructions** — [English PDF](v3/instructions/Hammerbrook-V3-EN.pdf?raw=true) · [简体中文 PDF](v3/instructions/Hammerbrook-V3-ZH.pdf?raw=true) · [186-step LDraw model](v3/instructions/V3-steps.mpd)

Keep **21325 Medieval Blacksmith** intact. With 804 pieces from **31120 Medieval Castle**, build a stream, a footbridge and a waterwheel workshop next door. In V3 the workshop chimney comes down nine plates, and two of its bricks become legs for the workbench.

![V3 panorama with the workshop and yard to the left of the original blacksmith’s house](v3/overall.png)

## Where to start in the guide

[![Step 55. Teal outlines mark the five new pieces on the paddle tips and hub.](v3/instructions/step-055-EN.png)](v3/instructions/Hammerbrook-V3-EN.pdf?raw=true)

*Page 59 · Waterwheel assembly. Select the sample page to download the full English guide (199 pages, 32 MB).*

- **Starting from loose parts?** Open the clickable contents on p. 2 or go to step 001 on p. 5. The 186 steps cover the expansion only. See p. 191 for placement and p. 194 onward for the parts list.
- **Already have V2?** Follow the upgrade on p. 4. Lower the chimney cap (steps 76–79), add only the 12 new pieces to the charcoal bin (157–160), then build the woodshed, workbench and supper table (166–186). Keep the wheel, hammer and stream as they are.
- **Inspecting the model?** Open the stepped MPD in an editor with the [LDraw parts library](https://library.ldraw.org/). It matches all 804 part placements in the [modular V3 model](v3/expansion.mpd). The pieces stay in their final local positions; use the PDF for camera angles and isolated assemblies.

![V3 yard in isolation: blue-roofed woodshed, stacked logs, charcoal bin, workbench and supper table](v3/yard.png)

*The surrounding buildings are hidden here. Place the loose tools and tableware separately. The full scene measures about 61.1 × 36.7 × 27.8 cm. Support the separate sections on a flat table rather than lifting them together.*

## Three versions, one castle

| V1 · Open up the workshop | V2 · Follow the stream | V3 · Make room for the yard |
| --- | --- | --- |
| [![V1 workshop and bridge](v1/mill.png)](v1/overall.png) | [![V2 projecting window and stone arch](v2/mill.png)](v2/overall.png) | [![V3 lowered chimney and yard](v3/mill.png)](v3/overall.png) |
| Twin timber arches frame the hammer. A two-stud-wide footbridge leads back to the smithy. | A projecting window gets its own dark blue roof. Stepped banks lead upstream to a stone arch. | A lower chimney leaves the house prominent. A woodshed, a charcoal bin flanked by lanterns and two tables fill the foreground. |

Select a detail above for the full scene. Each MPD is a complete expansion for that version, **not an add-on to the previous file**. The original house appears in the renders only.

| Version | Net change | In use | Left | Donor used | Files |
| --- | ---: | ---: | ---: | ---: | --- |
| V1 | +537 | 537 | 871 | 38.1% | [Model](v1/expansion.mpd) · [Ledger](v1/ledger.csv) · [Scan](v1/scan.json) |
| V2 | +181 | 718 | 690 | 51.0% | [Model](v2/expansion.mpd) · [Ledger](v2/ledger.csv) · [Scan](v2/scan.json) |
| V3 | +86 | 804 | 604 | 57.1% | [Model](v3/expansion.mpd) · [Ledger](v3/ledger.csv) · [Scan](v3/scan.json) |

V2 added 77 pieces to the workshop and 104 to the stream, net. V3 removed four chimney bricks and installed 90 pieces, including the two reused dark gray 3245c bricks. The ledgers track quantities by part, color and module against [Rebrickable 31120-1](https://rebrickable.com/sets/31120-1/), inventory 99973: 1,408 pieces excluding spares and separate minifigure inventories. No version exceeds that stock. Your own set may differ.

## What to test in bricks

These are digital prototypes. Static scans found no overlapping bounding boxes between the house and expansion. Edge–triangle checks flagged 0 of 1,955 candidate pairs in V1, 2 of 2,514 in V2 and 2 of 2,762 in V3. **Trial-fit window frame 60592 and grille 38320 first**: both V3 flags carry over from V2. The scan can miss coplanar or fully enclosed overlaps and did not exhaustively check the house itself.

The wheel does not drive the hammer. Vertical support checks could not confirm 11 side-mounted wheel parts in the final pose or 15 axle and wheel instances during assembly. Support them by hand as needed. Fit, friction, load capacity, moving clearances and stability have not been verified by simulation or a physical build.

## Credits

The combined renders use [Vincent Messenet (Cheenzo)’s community model of 21325](https://library.ldraw.org/omr/sets/1289) unchanged, under [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/). The source notes missing parts and prints. Renders use LDraw part geometry with simplified transparency, prints and edges.

Technique references: Michael Horvath and Mike Gallagher’s Datsville [bridge ramp](../../MOC-reference-library/models/dats-snotroad-bridgeramp-a/snotroad_bridgeramp_a.ldr) ([CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)) for the bridge approach, and Orion Pobursky’s [10226 propeller assembly](../../MOC-reference-library/models/nova-10226-geared-propeller/source.mpd) at step 69 (CC BY 2.0) for axle retention. The steps and four-bladed wheel were redesigned for the donor inventory; no reference assemblies were imported.
