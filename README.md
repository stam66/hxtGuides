# hxtGuides

Alignment guides and snapping for the [HyperXTalk](https://github.com/emily-elizabeth/HyperXTalk) IDE.

![Guides shown while dragging a control](images/screenshot.png)

## What it does

While you drag objects with the pointer tool, guide lines appear where the selection lines up with another object or with the card: left, centre and right, top, middle and bottom. The first guide in each direction also shows the distance to the nearest object, or to the card edge, on each side.

While being moved, the selection snaps to an alignment that is within 4 pixels. Snapping is off while resizing, for objects with `lockLoc` set, and while the IDE's grid is on, because the grid already rounds positions.

Edge guides mark a margin of 20 pixels inside the card: an edge of the selection lines up with, and snaps to, that distance from the same edge of the card.

Guides are also shown while you nudge the selection with the arrow keys, and while the Ctrl key is held as the mouse moves over the stack.

Where the IDE has a Guides item in its View menu, it turns the guides off and on.

The guides are temporary graphics on the card. They are removed when the drag ends and before the stack is saved.

## Installation

1. Make a folder named `com.hyperxtalk.plugin.hxtguides.1.2.0` inside your HyperXTalk extensions folder (`Documents/HyperXTalk/Extensions`).
2. Copy `hxtGuides.hyperxtalkscript`, `manifest.xml` and `api.lcdoc` into it.
3. Restart HyperXTalk.

To uninstall, delete that folder and restart.

## Origin and credit

hxtGuides is based on [DevGuides](https://github.com/DTByte-Ltd/DevGuides) 1.0.7 by DTByte-Ltd (formerly FerrusLogic), written for LiveCode in 2021. That repository is now archived and read-only, so this project continues the work independently. The guide drawing was rewritten for HyperXTalk and snapping was added; the idea, the look of the guides and the way the plugin hooks into the IDE come from the original.

## Licence

hxtGuides is released under the GNU General Public License, version 3: see [LICENSE](LICENSE).

The original DevGuides code is copyright (c) 2021 FerrusLogic and was released under the MIT licence. That notice is kept in [LICENSE-MIT](LICENSE-MIT), as the MIT licence requires.
