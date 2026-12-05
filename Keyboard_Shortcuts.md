# Astra IDE – Keyboard and Mouse Shortcuts

Every shortcut the IDE has, by the place where it works. Taken from the code on 2026-12-05.

**macOS:** where a key below is written **Ctrl** and marked ⌘, it is **Command** on a Mac.
Keys marked *Ctrl only* use the Control key on every system.

---

## 1. Anywhere in the main window

| Keys | What it does |
|---|---|
| Ctrl + N ⌘ | New Script |
| Ctrl + O ⌘ | Open File (any extension) |
| Ctrl + Shift + O ⌘ | Open Folder |
| Ctrl + S ⌘ | Save |
| Ctrl + Shift + S ⌘ | Save As |
| F5 | Run the current script |
| F6 | Stop the running program |
| F11 | Full Screen on / off (Esc also leaves full screen) |
| Alt + Space | Go to the Search box at the top right |
| Ctrl + F *(Ctrl only)* | Find in the editor (a one-line selection becomes the search text; with no file open, searches the root folder) |
| Ctrl + H *(Ctrl only)* | Find and Replace |
| F3 / Shift + F3 | Next / previous match |
| Ctrl + = or Ctrl + + *(Ctrl only)* | Zoom the editor in |
| Ctrl + − *(Ctrl only)* | Zoom the editor out |
| Ctrl + 0 *(Ctrl only)* | Reset the editor zoom |
| Esc | Close the Layout band (Settings > Layout) and return to Settings |

## 2. Editor

| Keys | What it does |
|---|---|
| Ctrl + X / C / V ⌘ | Cut / Copy / Paste |
| Ctrl + Z ⌘ | Undo |
| Ctrl + Y ⌘ | Redo |
| Ctrl + A ⌘ | Select all |
| Ctrl + / ⌘ (also Ctrl + numpad / and Ctrl + \\) | Comment the selected lines, or uncomment them when all are commented |
| Tab | Indent; with the suggestion list open, take the chosen suggestion |
| Shift + Tab | Outdent |
| Enter | New line, indented to match the block |

### Suggestion list (while it is open)

| Keys | What it does |
|---|---|
| ↑ / ↓ | Previous / next suggestion |
| Enter or Tab | Insert the chosen suggestion |
| ← / → | Close the list and move the caret |
| Esc | Close the list |

### Find and Replace bar (while it has the keyboard)

| Keys | What it does |
|---|---|
| Enter / Shift + Enter | Next / previous match |
| Enter in the Replace field | Replace this match |
| Ctrl + Alt + Enter | Replace all |
| Alt + M | Match case on / off |
| Alt + W | Whole word on / off |
| Alt + R | Regular expression on / off |
| Alt + F | Functions and classes only on / off |
| Esc | Close the bar |

## 3. Command Window

| Keys | What it does |
|---|---|
| Enter | Run the command |
| ↑ / ↓ | Previous / next command of the history (in a command of several lines: only from its first / last line) |
| Ctrl + C ⌘ while a command runs | Stop it |
| Ctrl + C ⌘ with text selected | Copy (from the history: copy only, never cut) |
| Ctrl + A ⌘ | Select all |
| Page Up / Page Down, Ctrl + Home / End ⌘ | Scroll the window |
| Esc | Clear the line being typed |
| ↑ / ↓ / Enter / Tab / Esc in the suggestion list | As in the editor |

## 4. File Explorer

### Selecting (new 2026-12-05, as in Windows, macOS and Linux)

| Keys | What it does |
|---|---|
| Click | Select one item |
| Shift + click | Select every item from the last one clicked to this one |
| Ctrl + click (⌘ + click on macOS) | Add an item to the selection, or take a selected one out again |
| Shift + ↑ / Shift + ↓ | Grow or shrink the selection by one row |
| Shift + Home / Shift + End | Select up to the first / last row |
| Ctrl + A ⌘ | Select every row |
| Ctrl + ↑ / ↓, then Ctrl + Space | Move the focus without selecting, then add or remove that row |

Cut, Copy, Copy Path, Delete and Open act on **every selected item**. Right-clicking inside a
selection of several keeps it and shows the menu for all of them (Open, Cut, Copy, Copy Paths,
Delete, Undo, Redo). A Delete of several items asks once and is one step of Undo.

### Acting on items

| Keys | What it does |
|---|---|
| Double click | Open a file where it belongs; a folder becomes the base folder |
| Alt + O (⌘ + ↓ on macOS) | Open |
| F9 | Run the selected `.nc` file from disk |
| Ctrl + X / C / V ⌘ | Cut / Copy / Paste |
| Alt + C (⌥ + ⌘ + C on macOS) | Copy Path (several items: one path per line) |
| Delete | Move to the Recycle Bin / Trash |
| F2, or a slow second click on the name | Rename |
| Ctrl + Z ⌘ | Undo the last file operation |
| Ctrl + Y (⇧ + ⌘ + Z on macOS) | Redo |
| F5 | Refresh |
| Alt + Enter (⌘ + I on macOS) | Properties |
| Double click on a group title | Open / close the group |

## 5. Variable Explorer and variable viewer

| Keys | What it does |
|---|---|
| Enter | Open the variable |
| F2 or Enter in a cell | Edit the cell |
| Ctrl + C ⌘ | Copy the selected cells |
| Ctrl + click ⌘ | Add a cell to the selection |
| ← / → (Ctrl ⌘ for a whole page) | Move across a wide variable |
| Esc | Leave a full-screen Variable Explorer / cancel an edit |

## 6. Plot windows

### Advanced Plot Window (Home > Plot) and `plot_show()` windows

| Keys / mouse | What it does |
|---|---|
| Mouse wheel | Zoom in / out at the pointer (with every tool) |
| Double click | Fit: the whole plot again |
| Zoom In tool: click / drag a box | Zoom in at a place / to the box |
| Zoom Out tool: click | Zoom out at a place |
| Pan tool: drag | Move the plot; a 3D plot turns |
| Data Tips tool: click | A tip on the nearest point of the data |
| Data Tips tool: Shift + click | One more tip |
| Data Tips tool: click a tip | Take that tip off |
| A second click on a tool | Put the tool down |

The Plot window's preview keeps its data tips and a zoom you made while it is drawn again
(it redraws whenever the workspace changes).

### Annotation column

| Keys | What it does |
|---|---|
| Enter in a text box | Take the text |

## 7. Windows and dialogs

| Keys | What it does |
|---|---|
| Esc | Close a dialog or a tool window (Cancel) |
| Enter | The dialog's default button (OK, Delete, Replace …) |
| Space or Enter on an Analysis switch | Turn it on / off |
| Enter in the History window | Run the chosen command again |
| Esc in the path bar | Leave the typed path |
