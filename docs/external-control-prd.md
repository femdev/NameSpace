# PRD: Control Namespace from other apps

Status: draft, in review · Branch: `feature/url-scheme` · Owner: femdev

## Problem

Namespace can only switch Spaces from its own menu or the ⌃⌥← "Back" hotkey. Nothing outside
the app can say "go to the Work Space": not a Stream Deck key, Raycast, Alfred, Shortcuts or a
shell script. Other apps also can't find out which Spaces exist or what they're called, so a
launcher or hardware button can't show Space names.

The only workaround is the Ctrl+1…9 "Switch to Desktop N" shortcuts. Those go by position, so
they break when desktops are reordered or added, and they only reach the display you're on.

## Goals

1. Other apps can switch to a Space by name, by position, or by its stable id, with one URL.
2. Other apps can trigger "Back" the same way.
3. Switching works for Spaces on **any connected display**, not only the current one.
4. Other apps can read the current list of Spaces (names, order, display, which is active)
   without private APIs, and see changes within a second.
5. Commands launch Namespace if it isn't running, then run.
6. Failures are visible: nothing switches and the user sees why.
7. No new permissions.

## Non-goals

- Renaming, clearing or otherwise changing anything from outside the app. URLs only navigate.
- An AppleScript dictionary or App Intents. A URL plus a state file cover the current needs.
- Creating, deleting or reordering Spaces.
- A Stream Deck plugin. That is a separate project that uses this feature.

## 1. URL scheme

New scheme `namespace://`:

| URL | Effect |
|---|---|
| `namespace://switch?name=Work` | Switch to the Space named "Work" |
| `namespace://switch?uuid=<uuid>` | Switch to the Space with that stable id |
| `namespace://switch?index=3` | Switch to the 3rd Space in the overall order (see below) |
| `namespace://back` | Toggle to the previous Space, same as ⌃⌥← |

```bash
open "namespace://switch?name=Work"
open "namespace://switch?name=Side%20Project"
open "namespace://back"
```

**Overall order** is display by display, left to right by the displays' arrangement in System
Settings, then each display's Spaces in Mission Control order. `index` counts through that
whole list, starting at 1.

**Name matching** ignores case, accents and surrounding whitespace, and is otherwise exact. No
prefix or fuzzy matching, so a command never lands on the wrong Space. If two Spaces share a
name, the first in overall order wins and the duplicate is logged.

**When a command can't run** (unknown name, index out of range, bad URL): nothing switches, the
system beep plays, and the menu-bar title shows the reason for about 2 seconds, for example
`⚠︎ No Space "Wrok"`. Missing permissions open the Setup window, as they do today.

**"Copy Link to This Space"** is a new menu item that copies
`namespace://switch?name=<current name>`. It is disabled for Spaces without a custom name,
since fallback names aren't stable.

## 2. Switching across displays

Today `SpaceCatalog.currentDisplaySpaces()` only reads the display that `NSScreen.main` points
to, and the Ctrl+N / Ctrl+Arrow keystrokes act on the display that currently has focus.

Changes:
- `SpaceCatalog` reads **all** displays from `CGSCopyManagedDisplaySpaces`, including each
  display's identifier, its current Space, and its frame (for left-to-right ordering).
- To switch to a Space on another display, Namespace first moves focus to that display, then
  sends the keystroke for that display's Space number, then restores the pointer position.
- The menu's "All Spaces" list groups Spaces by display.

**Spike first.** How macOS decides which display receives Ctrl+N is not documented. Before
building the rest, a short spike will test, on macOS 26 with three displays:
1. warping the pointer to the target display (`CGWarpMouseCursorPosition`), then Ctrl+N;
2. clicking or focusing a window on that display, then Ctrl+N;
3. any other approach the spike turns up.

It records which one works reliably and how noticeable it is. If none is reliable, cross-display
switching is dropped from this release and URLs targeting another display fail with
`⚠︎ "Work" is on another display`. The rest of the feature doesn't depend on the spike.

## 3. State file

Namespace writes its current view of the Spaces to
`~/Library/Application Support/Namespace/state.json`:

```json
{
  "version": 1,
  "running": true,
  "updatedAt": "2026-12-15T10:42:07Z",
  "focusedDisplay": "37D8832A-...",
  "back": { "uuid": "4C65...", "name": "Work" },
  "displays": [
    {
      "id": "37D8832A-...",
      "frame": { "x": 0, "y": 0, "width": 1920, "height": 1080 },
      "currentSpace": "7F54...",
      "spaces": [
        { "uuid": "7F54...", "name": "Main", "customName": true },
        { "uuid": "4C65...", "name": "Work", "customName": true },
        { "uuid": "9C2A...", "name": "Space 9C2A", "customName": false }
      ]
    }
  ]
}
```

- Displays are listed left to right, so reading the spaces in file order gives the same overall
  order that `index` uses.
- It is rewritten when the active Space changes on any display, when a Space is renamed or
  cleared, when displays are connected or disconnected, and at launch.
- Writes are atomic (write to a temp file, then rename), so readers never see half a file.
- The file is created with mode 0600 inside the app's own folder. It only holds Space ids and
  the names the user typed.
- `version` lets readers detect future format changes. New fields may be added within a
  version; removing or renaming fields bumps it.
- On quit, Namespace rewrites the file with `"running": false`, so readers can tell it isn't
  running.

## Implementation outline

Following the existing conventions: pure parsing and resolution in testable seams, system
calls kept thin.

- `Info.plist`: add `CFBundleURLTypes` for `namespace`.
- `URLCommand.swift` (new, pure): parses a URL into `switchToName`, `switchToUUID`,
  `switchToIndex` or `back`, or an error. Names are capped at 100 characters.
- `SpaceResolver` (new, pure): resolves a name, uuid or index against the all-displays list.
- `SpaceCatalog`: all-displays reading plus a pure `orderDisplays` helper (left to right).
- `StateWriter.swift` (new): builds the JSON (pure, tested) and writes it atomically (thin).
- `SpaceSwitcher`: cross-display path from the spike.
- `AppDelegate.application(_:open:)`: parses and forwards to `StatusBarController`. On a cold
  launch the URL can arrive before the status bar exists, so the command is held and run once
  setup finishes.
- After handling a URL, Namespace must not keep keyboard focus.
- README section "Control Namespace from other apps", `Namespace/CLAUDE.md` file map,
  CHANGELOG entry. Target version 0.3.0.

## Security and privacy

- Any app can open a `namespace://` URL, and so can a web page once the user accepts the
  browser's confirmation. The only actions are moving between the user's own Spaces, which is
  why URLs can't rename or clear.
- URL text is never inserted into AppleScript. Switching uses the resolved numeric Space id.
- The state file is readable only by the user's account. Nothing is sent over the network.

## Test plan

**Unit tests**
- `URLCommandTests`: each command; percent-encoded names; unknown host; missing, empty or
  too-long values; index 0, negative, non-numeric.
- `SpaceResolverTests`: case, accent and whitespace matching; no prefix match; duplicates pick
  the first; uuid lookup; index across two displays; out of range.
- `DisplayOrderTests`: left-to-right ordering, including a display placed left of the main one
  (negative x).
- `StateWriterTests`: JSON shape, ordering, `customName`, `back`, the `running: false` form.

**Manual (two or more displays, "Displays have separate Spaces" on)**
1. Name Spaces on each display. `open "namespace://switch?name=<name>"` for a Space on each
   display lands on it, and the pointer ends up where it started.
2. Reorder Spaces in Mission Control and repeat. Same results.
3. `namespace://back` toggles between the last two Spaces, including across displays.
4. `namespace://switch?name=nope` beeps, shows the warning for about 2 seconds, doesn't switch.
5. Quit Namespace, open a switch URL. The app launches and switches.
6. Typing in an editor on the target Space keeps keyboard focus after a URL switch.
7. "Copy Link to This Space", then `open` the copied link from another Space, returns to it.
8. `state.json` updates within a second of switching, renaming, and plugging in or removing a
   display, and shows `"running": false` after quitting.

## Upgrading from builds before the bundle-id change

Builds before `f341dd9` used a different bundle id and stored names in a different preferences
domain, so a fresh build starts with no names. Copy them once:

```bash
defaults export <old-bundle-id> - | defaults import com.namespaceapp.Namespace -
```

The new bundle id also needs Accessibility and Automation granted once (Setup window).
