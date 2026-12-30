# Contributing to ROOTED

Thank you for your interest in improving ROOTED. Contributions of code, documentation, testing, accessibility feedback, and thoughtful ideas are welcome.

ROOTED is intended to support Christian spiritual growth across denominations. Please help keep the project welcoming, respectful, privacy-conscious, and free of pressure or spiritual scorekeeping.

## Ways to contribute

- Report a reproducible bug or suggest an improvement through a GitHub Issue.
- Improve wording, spelling, Scripture references, or documentation.
- Test the site on different browsers, screen sizes, and assistive technologies.
- Improve keyboard navigation, contrast, focus states, and reduced-motion support.
- Submit a focused code change that fixes a problem or adds a clearly scoped feature.

## Before you start

1. Check existing Issues and Pull Requests to avoid duplicating work.
2. For a substantial feature, open an Issue first to discuss the goal and approach.
3. Keep changes focused. Small, reviewable pull requests are easier to maintain.
4. Do not include private prayer requests, personal information, API keys, passwords, or other secrets in code, screenshots, issues, or commits.

## Local setup

ROOTED is a static HTML, CSS, and JavaScript app. No package manager or build process is required.

1. Clone or download the repository.
2. On Windows, double-click `start-local.bat`; on macOS/Linux, run `./start-local.sh`.
3. Visit `http://localhost:8000` when using the local server. Alternatively, open `index.html` directly in a modern browser.

## Development guidelines

- Keep the app usable on mobile and desktop.
- Preserve the forest-green and cream visual identity unless a design change is discussed first.
- Keep animations subtle and respect `prefers-reduced-motion`.
- Use semantic HTML, clear labels, keyboard-accessible controls, and visible focus states.
- Avoid adding dependencies unless they provide clear value and are documented.
- Do not claim that ROOTED provides live community, accounts, cloud sync, pastoral care, or security features that are not implemented.
- Protect user privacy. Journal content should remain local unless a future, explicitly designed and documented sync feature is approved.
- Do not add copyrighted Bible translation text without confirming the relevant permission or licence.
- Keep faith-related language gracious and welcoming across Christian traditions; avoid presenting one denomination's distinctives as universal.

## Testing checklist

Before submitting a pull request, please check what applies:

- [ ] The page opens without console errors.
- [ ] Navigation between sections works.
- [ ] Forms validate required fields and save entries.
- [ ] Saved entries remain after refreshing the same browser.
- [ ] JSON export works and contains the expected data.
- [ ] Delete-data confirmation works as described.
- [ ] Layout works on a narrow mobile screen and a desktop screen.
- [ ] Keyboard focus is visible and controls have meaningful labels.
- [ ] Reduced-motion preferences are respected.
- [ ] Documentation reflects the actual behaviour of the app.

## Pull request guidance

Please include:

1. A short description of the change and why it is useful.
2. Steps to test the change.
3. Screenshots or a short screen recording for visual changes, if practical.
4. Notes about any known limitations or follow-up work.

Be kind and constructive in reviews. Maintainers may request changes, ask questions, or close contributions that do not fit the project's purpose, privacy expectations, or maintenance capacity.

## Questions

If you are unsure whether an idea fits ROOTED, open an Issue to discuss it before spending time implementing it. Thank you for helping ROOTED grow with care.
