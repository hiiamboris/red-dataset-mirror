# Red / Red/View lessons for AI-assisted application development

**Contribution for Red/Sensei (Boris / hiiamboris)**  
**Contributor:** Graham Chiu  
**Date prepared:** 29 December 2026  
**Scope:** Generalisable lessons from building a non-trivial Windows Red/View desktop database application, August 2026.

## How to use this note

These are practical failure modes and fixes recovered from our development checkpoints and source-change notes dated 13–28 August 2026. They are intended as useful retrieval material for AI agents writing Red: a question or symptom, the underlying mistake, and a corrected pattern.

- **Observed** means the behaviour or fix was documented in the original development work. It is not a claim that every example has been retested today.
- **Regression-tested** means the original engineering record describes a runtime regression check.
- **Illustrative** snippets translate those fixes into neutral examples; they are not independently executed standalone programs.
- The original HTTPS example explicitly identified Red 0.6.6; the precise executable build is not recorded for every other observation. Platform-dependent observations were on Windows. Please retest against current builds and other backends before generalising.

No application records, credentials, private endpoints, deployment details, source dumps or screenshots are included.

## 1. Keyboard focus: VID declaration vs runtime

**Status: observed — Windows.**

Initial focus is a VID option. Later focus changes use Red/View's `set-focus`, rather than assuming the REBOL/View `focus` function is available.

```red
Red [Needs: 'View]
view [
    entry: field focus
    button "Focus field" [set-focus entry]
]
```

For a custom face, the original application used this VID syntax to make it focusable:

```red
custom: base 120x28 "Custom" with [flags: 'focusable]
```

The latter is a fragment for a simple face with no other flags. If the face already needs flags, preserve them rather than replacing them blindly.

**Caution:** a custom `base` face is not equivalent to a native button or field. Test mouse activation, Tab, Enter and Space separately. Assigning focusability alone does not implement keyboard activation or accessibility.

## 2. Custom coloured controls need explicit input behaviour

**Status: observed — Windows.**

In the original application, a coloured native button did not display the desired background. A coloured `base` provided the desired appearance, but it did not behave like a native button automatically. The tested exit control used an explicit `on-down` action.

Illustrative fragment:

```red
base 100x30 "Close" red on-down [
    unview/only win
]
```

Here `win` is the open window face. The choice of `on-down` is specifically the historical workaround; for a general control, decide whether activation belongs on press or release and implement keyboard behaviour too. Prefer native controls when their semantics are desirable.

## 3. Do not call SHOW on an unattached face

**Status: observed; fixed during development.**

Symptom:

```text
VIEW - face not linked to a window
```

A preparation function populated a window's list before opening that window and called `show` on the list. The face had not yet been attached to a displayed window.

Separate the two stages:

```red
; list-face and win are already created by LAYOUT.
list-face/data: copy items
view/no-wait win

; Only after the face belongs to the displayed window:
list-face/data: copy updated-items
show list-face
```

Populate the underlying data before opening the window. For a later refresh, update the attached face and show it as necessary. Keep preparation functions independent of display lifecycle.

## 4. Explicitly identify which window to close

**Status: regression-tested — Windows.**

A bare `unview` is not an appropriate generic "close this dialog" operation when multiple windows coexist. Keep the actual window face and close it explicitly:

```red
unview/only preview-window
```

Do not substitute `quit` when the intended action is to close a window while leaving a development console or application process alive.

The application also tested session teardown while transient image previews, PDF previews and a modeless document-processing window were open. Its central teardown routine inspected `system/view/screens/pane`, closed the relevant transient windows with `unview/only`, and cleared the session. Exactly one login window remained, and reopening the application session did not bring the old windows back.

**Agent guidance:** use explicit window ownership or enumerate known application windows; do not indiscriminately close unrelated windows. For privacy-sensitive applications, close dependent windows as part of logout, not just the main view.

## 5. Restore focus after modal or blocking work

**Status: observed — Windows.**

After a modal preview closed or a blocking request finished, the owning modeless window was not reliably returned to the foreground. Applying `set-focus` to its intended child control restored focus in the tested application.

```red
; After closing the preview, while the owner remains open:
set-focus instructions-area
```

This is a backend-specific observation, not a universal guarantee that `set-focus` raises any arbitrary window. Test the owner/child lifecycle and keyboard target.

## 6. VIEW can block the continuation of a script

**Status: observed in test harness.**

On a cold start, the application called:

```red
view/flags main-window [resize]
```

Test-harness overrides installed after that call were not reached until the window's blocking View loop unwound. This made the harness appear to have installed its overrides when it had not.

Install overrides and initialisation before entering a blocking View loop, or deliberately choose the non-blocking API (`view/no-wait`) and arrange the application's event-loop lifecycle accordingly. Merely putting code lower in the same script does not make it execute during the running View.

## 7. VID flow: BELOW, ACROSS, RETURN and nested panels

**Status: observed and corrected during development.**

In a `below` layout, putting `return` before a tall list did not simply advance it to the next vertical row; controls could move into another column. Conversely, putting an `across` button row directly inside a vertical layout changed subsequent flow, with later status controls clipped to the right.

A separate nested panel isolates the horizontal row:

```red
Red [Needs: 'View]
view [
    below
    text "Items"
    text-list 240x120 data ["One" "Two"]
    panel [
        across
        button "Refresh"
        button "Close"
    ]
    text "Status"
]
```

This is a neutral illustrative layout, not the original application. Think about the current flow direction before using `return`. Use nested containers for layouts with different directions rather than assuming the outer direction will resume automatically.

Long labels in tightly sized forms can also wrap into a clipped second line. In the original Windows layouts, explicit text-face dimensions solved a number of these problems. Test long translations, not just short English labels.

## 8. Dynamic initial text: separate VID from ordinary evaluation

**Status: observed — development release fix.**

A `rejoin [...]` expression placed directly after an `area` declaration was not interpreted as the intended dynamic initial text in the original VID layout. The corrected code created the face first, then assigned its initial value after `layout` returned.

```red
Red [Needs: 'View]
win: layout [
    output: area 300x80
]
output/text: rejoin ["Count: " 42]
view win
```

This is a reliable design pattern from that incident: build the face tree, populate it with computed values, then display it. Do not assume that arbitrary ordinary Red expressions are accepted in every position of a dialect. Consult current VID documentation for any supported inline evaluation form.

## 9. Guard against series aliasing in control data

**Status: observed and fixed.**

A list's data was initially assigned the same block that served as the application's source collection. Running `clear list-face/data` unexpectedly cleared the source too. This is series aliasing, not a View refresh problem.

```red
records: ["One" "Two"]
; Once list-face has been created:
list-face/data: copy records
```

Give the view an independent outer data block when the underlying collection must survive view clearing and replacement. `copy` here is a shallow copy; nested mutable records may still be shared. Choose intentional ownership or deeper copying when required.

Regression check: clear the view data and confirm the model collection remains intact.

## 10. Resizing: baseline geometry and dependent anchors

**Status: observed — Windows.**

A resizable top-level window used `view/flags win [resize]` and an `on-resizing` actor. Baseline geometry was explicitly captured with:

```red
baseline-size: as-pair face/size/x face/size/y
```

The application used this rather than assuming `copy face/size` was an appropriate way to snapshot a `pair!` value.

When a list expands vertically, controls below it must move with its lower edge. When a workspace expands horizontally, its right-aligned controls must follow the right edge. The original fix updated these dependent offsets and sizes in the resize actor. Small inputs that do not need to grow were kept fixed-width.

**Agent guidance:** record initial geometry once; calculate every resize from that baseline rather than accumulating successive changes. Test enlargement and shrinkage, not just one resize.

## 11. Synchronous HTTPS can freeze the View event loop

**Status: observed in the running application — Windows.**

A synchronous `write` to an HTTPS service sometimes took several seconds. Even a modeless progress window could not repaint; a one-second GUI heartbeat stopped until the call returned.

A local heartbeat can be implemented with a tiny timer face:

```red
; Illustrative VID fragment:
clock-face: base 1x1 rate 0:0:1 on-time [
    update-heartbeat-display
]
```

The original application separated this one-second UI heartbeat from slower session housekeeping. The heartbeat made the event-loop stall visible and distinguished it from network service health.

**Design implication:** a progress window or a View timer is not an asynchronous I/O primitive. Do not put slow synchronous calls on the UI event path and expect other View events to keep running. Move the operation to an asynchronous service or worker with a non-blocking result path. Our project investigated a separate local Rebol3 helper for this purpose; this note does not claim a general asynchronous Red HTTPS implementation was completed.

## 12. Capture one application window instead of the desktop

**Status: observed.**

The application captured its own main window using Red/View's `to-image` on the window face. It captured the current resized dimensions, rather than capturing the entire Windows desktop.

Illustrative fragment:

```red
save %window.png to-image main-window
```

This can support reproducible GUI bug reports and visual regression tests. Use synthetic or anonymised test data when distributing captures.

## 13. Red expression and value-type pitfalls

**Status: observed outside, but directly relevant to, View development.**

### IF versus EITHER

Do not copy an `if condition [...] else [...]` construct from another language. Use `either` for two branches:

```red
either condition [
    ; true branch
][
    ; false branch
]
```

### Infix evaluation and prefix functions

The original time-check expression `absolute delta <= threshold` did not evaluate as the programmer intended: `absolute` received the comparison result. Make the intermediate result explicit:

```red
magnitude: absolute delta
within-limit?: magnitude <= threshold
```

This is a useful rule for generated code whenever a function argument and infix comparison are adjacent.

### Equality and case

The original application used `==` where strict comparison of strings mattered, instead of case-insensitive `=`. This was important when preserving distinctions between a normalised match and the original data.

Illustrative probe:

```red
probe "ABC" = "abc"
probe "ABC" == "abc"
```

### REJOIN result type and CLI output

The development notes record that `rejoin`'s result type follows the leading value. Use an explicitly string-valued first item when building UI text rather than relying on implicit conversion:

```red
message: rejoin ["" count " items"]
```

A CLI helper also needed `trim/lines` for output containing newlines. Be aware that whitespace normalisation can affect meaningful internal newlines; select the trim operation appropriate to the data.

## 14. HTTP metadata without invoking an external utility

**Status: observed with Red 0.6.6.**

The original application used native HTTPS:

```red
response: write/info url [GET]
```

It recorded the returned shape as `[status headers body]` and retrieved the HTTP Date field with:

```red
server-date: select response/2 'Date
```

Here `url` is an appropriate URL value. Verify the return structure, status and the presence of the header rather than assuming success. No external curl executable was required for that historical case.

## 15. GUI regression testing: native coordinates, data state and build provenance

**Status: historical tests and engineering recommendations.**

- Windows native coordinate-based automation needed the testing process to be DPI-aware before comparing clicks with native window positions (the harness used `SetProcessDPIAware`). Do not assume a particular DPI-awareness mode fits every application; verify coordinate spaces and scaling.
- Automate repetitive actions deterministically, leaving the AI to investigate failures rather than manually click through every test.
- Assert application state after interactions, not just that a screenshot looks correct. In the original logout check, the test examined both the windows remaining and cleared session state.
- When a release bootstrap loads modules from a downloaded or cached manifest, changing sibling development files is not sufficient to change the running program. Check the actual loaded version, module inventory and cache invalidation. A missing module in one loader caused a word with no value even though the development loader worked.
- Verify both development and production loading paths, and include all new modules and non-Red helper files in the package manifest. Show a build identifier in diagnostic output or the window title.

## Suggested follow-up for Red/Sensei

The highest-value entries for a coding agent are probably **SHOW before VIEW**, **window ownership**, **VID flow**, **series aliasing**, **focus**, and **blocking I/O**. They each address a symptom that can be surprisingly difficult to diagnose from generated source alone.

Please review these historical observations against current Red documentation and builds, correct any oversimplification, and create standalone runnable regression examples wherever useful. Platform-specific behaviour and version-specific workarounds should retain those qualifiers when indexed.

This is an initial contribution, not an exhaustive account of all our Red experiments.
