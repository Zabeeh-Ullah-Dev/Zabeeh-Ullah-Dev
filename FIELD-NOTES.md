# Developer field notes

Practical lessons from real open-source fixes. Each case links to its merged pull request so you can read the code, tests and review history for yourself.

[Back to my GitHub profile](https://github.com/Zabeeh-Ullah-Dev)

## 01. Mobile UI: measure the tap target, not the icon

A control that looks fine on desktop can be awkward to use on a phone. In Flisk Code, a compact composer used 28 × 28px controls on narrow screens. The fix wrapped the controls at widths up to 640px and increased their hit areas to 44 × 44px, without changing the desktop layout.

**Try this in your own app:**

1. Open the page at 360px and 390px viewport widths.
2. Measure the actual button bounding boxes, not just their SVG icons.
3. Check overflow, focus, and the button's interaction after the layout wraps.
4. Repeat at a desktop width to catch an unintended regression.

[Read the merged fix and screenshots (#784)](https://github.com/flisk-sh/code/pull/784)

**Evidence:** 2,734 tests passed; synthetic Chromium viewport checks confirmed the new dimensions. Physical phones, mobile Safari and the on-screen keyboard were not tested.

## 02. Keyboard accessibility: test the transition, not only the final state

A disappearing popup can still be mounted during its exit animation. In Base UI Select, Escape followed immediately by Shift+Tab could leave focus on a hidden focus guard instead of the trigger. The fix passed the trigger to the existing focus manager.

**Try this in your own app:**

1. Open a menu or select with the keyboard.
2. Close it with Escape.
3. Press Shift+Tab before the exit animation finishes.
4. Check which element has focus both during and after the transition.

[Read the merged fix and regression test (#6491)](https://github.com/mui/base-ui/pull/6491)

**Evidence:** the new test failed without the fix and passed with it; all 66 tests in the affected Chromium test file passed. The popup is intentionally kept mounted, so the test checks accessibility and focus rather than unmounting.

## 03. Developer tooling: make different commands agree

Two CLI commands that represent the same URL should agree about formatting. In Flisk CLI, two route-formatting paths disagreed on whether to append the default HTTP port. The fix preserved custom and non-default port behavior while aligning default-port output.

**Try this in your own app:**

1. Compare text and JSON output for the same input.
2. Test default and non-default ports separately.
3. Test explicit URLs and custom domains as negative controls.
4. Confirm any intentional output change in the docs.

[Read the merged fix and test evidence (#1605)](https://github.com/flisk-sh/flisk-cli/pull/1605)

**Evidence:** six regression cases failed before the fix and related suites passed afterward. Default-port behavior was checked in mocked command tests; the rebuilt command was also checked using port 8080. No live Docker/Tilt validation was performed.

---

These are AI-assisted contributions, with their original scope and evidence linked above. Feedback is welcome. If you find the examples useful, follow my [GitHub profile](https://github.com/Zabeeh-Ullah-Dev) for future project updates and open-source work.
