---
name: cua-efficient-ops
description: Operate browser or desktop UI and check usability. Preserve the user's gestures, intermediate feedback and final outcome across Playwright, IAB and desktop CUA.
---

# Efficient UI operations

Respect the requested tool, scope and permissions. Prefer headless Playwright for web work, including pointer and visual checks. Use IAB to share a view, hand off or reuse a signed-in page. Reserve desktop CUA for native UI or browser gaps. It needs explicit user approval on the active desktop. Otherwise use an isolated environment such as a separate VM whose input and windows cannot reach the user's desktop, or report the gap. Another window, session or virtual desktop on the same machine is insufficient.

## Keep the interaction under test

Use shortcuts for setup and locators for routine actions. For usability checks follow the visible route, observing cues before, feedback during and the result after the action. In black-box tests inspect rendered UI and targeted control state only. Avoid whole-document dumps that can expose scripts.

- **Discovery** — Check the initial viewport before DOM hints or rehearsal. Follow visible cues with `mouse.wheel()` and check the settled view. Disclose prior route knowledge for first-use tests.
- **Clicks** — For hit testing, use `mouse.click(x, y)` at the intended viewport point. Check obstruction and focus before typing. Sample the center and points just inside both edges. Limit claims to the points tested. Refine a boundary only if its location matters. Test Tab separately.
- **Typing** — Use `keyboard.type()` in chunks or `keyboard.press()` per key. Check masks, suggestions and errors before blur or submit. Use `fill()` only when intermediate states do not matter.
- **Menus and dragging** — Open the control and choose the visible option. For hover, move from trigger to item with `mouse.move()` in small steps across the gap. Check visibility along the path. Two endpoint hovers skip it. For drags, press on the handle, move in steps, check feedback, release and verify.

Never replace a tested gesture with force, synthetic events, DOM changes or API calls. Keep the original failure even if a workaround succeeds.

## Stop when the evidence is sufficient

Group compatible checks and stop dependent actions on a failed prerequisite. Wait for a bounded success or error signal. Capture transient feedback. Check focus, target and loading before a safe retry. Once a failure and its contrast are clear, move to the next risk.

Verify the outcome against an independent expectation. For persistence reopen the same record. Check uncertain writes before retrying. Isolate interfering runs. When switching tools carry the role, record and remaining checks, then recheck session and viewport. Report expected and actual results and any gaps.
