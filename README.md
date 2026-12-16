![TACPLANR, the P5 Operation Planner for BRM5](banner.png)

A map planner for BRM5 operations. Put down units, draw routes, split the plan into phases, then play it back or record it for the briefing.

It is a single file. Open `RoTac.html` in a desktop browser. There is nothing to install.

## Quick start

1. Press **MAP** and load your map image. Large images (up to 16K) work if your machine has the memory.
2. Pick a shape and color, then deploy **BLUFOR**, **OPFOR**, **ALLY** or **TGT**.
3. Draw a route with **PATH**, starting on or next to a unit.
4. Press **PLAY** and the unit follows it.
5. Press **[+ COPY]** to start the next phase from where you are.
6. Press **SAVE** to keep the operation as a `.json` file.

## Tools

| Tool | Use |
| --- | --- |
| MOVE | Drag anything. Double-click to delete. |
| RESIZE | Drag right to enlarge, left to shrink. |
| RECOLOR | Apply the selected color. |
| EDIT TXT | Change a text label. |
| DRAW | Freehand markings. |
| PATH | Single line, or a multi-point stencil (click the last point to finish). |
| ZONE | Circle, rectangle, or polygon (click the first point to close). |
| PING | A temporary marker for calling out a spot. |
| KIA | Mark a unit as down. |
| + CAMERA VIEW | Pin a ground screenshot to a location. |

Right-click any object to attach intel. Hover over it to read the note.

## Controls

| Input | Action |
| --- | --- |
| Mouse wheel | Zoom |
| Middle-drag, or Space + drag | Pan |
| Ctrl + Z | Undo |
| L | Lock the screen |

**FREE ZOOM** removes the usual zoom and pan limits. **ICON SIZE** scales every unit and camera at once.

## Recording

Choose resolution (up to 1080p), frame rate (24, 30 or 60) and quality, then press **REC ANIM**.

**Standard** and **High** save a video. **Lossless** saves PNG frames in a ZIP and runs slower while it captures. To build a video from the frames with FFmpeg (match the frame rate you recorded):

```
ffmpeg -framerate 30 -i frame_%06d.png -c:v libx264rgb -qp 0 briefing.mkv
```

## Saving

The planner auto-saves in your browser every 30 seconds and after most changes. Browser storage can be cleared, and large camera images may be left out of the auto-save, so **SAVE** a copy of anything you want to keep.

**WIPE** erases the whole operation.

## Appearance

**THEME** recolors the interface. **EDIT** on the legend changes its title, colors and entries. The legend does not appear in image exports or recordings.
