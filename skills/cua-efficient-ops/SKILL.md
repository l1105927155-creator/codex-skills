---
name: cua-efficient-ops
description: Use for browser and desktop UI operations and interaction tests. Choose or combine Playwright, the in-app browser (IAB) and desktop computer use (CUA) while preserving the gestures and feedback under test.
---

# Efficient UI Operations — Playwright, IAB & CUA

Respect requested tools, scope and permissions. Optimize setup and repeated observations. Preserve every action and intermediate state that could reveal the defect being tested.

## Choose per step

- **Setup or routine work** — Use shortcuts, paste, defaults or existing state when they preserve preconditions. Verify the requested outcome.
- **Business checks** — Keep required business transitions. Use locators and assertions for speed. Derive expected values independently. Verify persistence by reopening the same record or reading stored data. A toast proves only that feedback appeared.
- **Interaction checks** — Exercise the specified input method. For general usability, follow the visible path a user would reasonably try. Observe cues before, feedback during and the result after the action. Judge this separately from business success.

Prefer headless Playwright for web work, including visual and pointer tests. Use isolated contexts and separate test records for independent parallel runs. Choose IAB for shared inspection, handoff or reusing a signed-in page. Reserve desktop CUA for native UI or gaps in browser controls. Use desktop CUA only in a separate isolated environment such as a dedicated virtual machine or cloud desktop whose input and windows cannot reach the user's active desktop; there it needs no separate approval. A new window, virtual desktop or ordinary session on the user's own machine does not qualify. On the user's active desktop, do not use CUA unless the user explicitly requests or approves it; report the gap instead.

## Preserve the interaction in Playwright

Locators can identify targets. A normal `locator.click()` suits an ordinary click. When the risk involves how a user finds, reaches or operates a control, test that part explicitly:

| Check | Action and evidence |
|---|---|
| Discovery and scrolling | Inspect the initial viewport screenshot before DOM hints or route rehearsal. Follow visible cues with `mouse.wheel()`, checking the settled viewport. Auto-scroll can hide an unreachable or obscure control. |
| Hit area and focus | Click the intended visible point with `mouse.click(x, y)` in viewport CSS pixels. Check obstruction, focus and visible response before typing. Tab or programmatic focus cannot prove click focus. Test Tab separately for keyboard navigation. |
| Typing and validation | After checking focus, use `keyboard.type()` in chunks or `keyboard.press()` for individual keys. Observe masks, suggestions and errors before blur or submit. Reserve `fill()` for cases where intermediate input does not matter. |
| Menus and pickers | Open the control, inspect options and click the visible choice. For hover menus move through the actual path with `mouse.move()` and steps. Check whether the menu stays open. Direct selection skips this path. |
| Dragging | Move to the handle, press down, move in steps, inspect drop feedback, release and verify the result. |

Never substitute forced clicks, dispatched events, DOM changes or API calls for a tested gesture. If a browser tool cannot exercise the required native behavior, switch tools or report the gap.

## Reuse evidence and recover

Group compatible cases. Batch predictable actions only when required feedback survives and failed prerequisites stop the sequence. Wait for meaningful success or error signals with a bound. Capture transient states before the next action. Resume from the last verified state after optional probe failures.

Reuse a compact route across tools: role, record, visible labels, transitions and remaining checks. Recheck current state and viewport, never carry coordinates or assume shared sessions. Replay only missing interactions unless continuity or the request requires a full run. Reset interfering state. Disclose prior route knowledge for first-use assessments.

Preserve the first failure. Check target, focus, overlays and loading before a safe retry. Confirm uncertain writes before repeating them. If Enter works after a failed click, keep the click finding and continue independent checks. Report failures with expected and actual behavior, then evidence gaps and coverage.
