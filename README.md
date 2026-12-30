# ROOTED

**Grow deeper in faith. Walk closer with God.**

ROOTED is a free, beginner-friendly Christian spiritual growth companion for people from all Christian denominations and backgrounds. It offers a calm, private place to engage with Scripture, build a prayer rhythm, record reflections, and follow guided Bible-reading journeys—without turning faith into a score or competition.

> **Project status:** Early-stage, single-page web app. ROOTED is actively being developed; community tools are currently discussion prompts for offline groups, not a live social network.

## What ROOTED offers

- **Daily Scripture and reflection:** A rotating daily verse from the public-domain King James Version (KJV), with a short reflection prompt.
- **Prayer journal:** Record prayer requests, gratitude, personal prayers, and answered prayers.
- **Bible reading log:** Keep a simple record of passages read and personal notes.
- **Personal reflections:** Capture what stood out and one practical response.
- **Faith goals and daily check-ins:** Set gentle intentions and mark small daily practices.
- **Guided reading plans:** 7-day prayer, 21-day journey through selected passages about Jesus, and 30-day Psalms and wisdom plans.
- **Growth overview:** Review your activity without assigning a score to your faith.
- **Community prompts:** Use Scripture-based questions with a church, small group, friend, or study group.
- **Privacy controls:** Export your data as JSON or delete locally stored ROOTED data.
- **Calm, responsive design:** Forest-green and cream styling, subtle motion, and support for reduced-motion preferences.

## Try ROOTED online

The public GitHub Pages site is intended to be available at:

https://dyrosgrafix-code.github.io/my-first-project/

If the site does not load after a commit, check **Settings → Pages** and confirm deployment from the `main` branch and `/ (root)` folder. GitHub Pages may take a few minutes to publish changes.

## Run ROOTED locally

ROOTED is a static website and has no build step or package dependencies.

1. Download or clone this repository.
2. Open the repository folder on your computer.
3. Double-click `index.html` to open it in a modern browser.

For a local development server, you can also run this command from the repository folder if Python is installed:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000 in your browser.

## Publish updates with GitHub Pages

1. Open the repository on GitHub.
2. Choose **Add file → Upload files**, or edit the relevant file directly.
3. Add or replace the files you want to publish.
4. Commit the changes to the `main` branch.
5. Wait for GitHub Pages to finish deploying, then refresh the site.

## Privacy and data storage

ROOTED currently stores journal entries, check-ins, goals, and reading-plan progress in the browser's `localStorage` on the device and browser profile being used. The data is not sent to a ROOTED server and does not automatically sync between devices. Anyone with access to the same browser profile may be able to access the data.

Use **Export my ROOTED data** to save a JSON backup before clearing browser data or changing devices. The **Delete all local data** control permanently clears ROOTED data stored by the app in that browser. ROOTED does not currently provide user accounts, cloud backup, or cross-device synchronisation.

## Scripture and denominational approach

The Scripture quotations currently included in the app are from the public-domain King James Version (KJV). Reading plans provide references so people can read passages in their preferred Bible. Additional translations may be added only after checking their copyright and licensing requirements.

ROOTED aims to welcome Christians across traditions. Its prompts are intended for personal reflection and conversation, not to replace Scripture, a local church, pastoral care, or a denomination's teaching.

## Contributing

Bug reports, accessibility feedback, documentation improvements, and thoughtful feature suggestions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request. The project direction is outlined in [ROADMAP.md](ROADMAP.md).

## License

ROOTED is released under the MIT License. See [LICENSE](LICENSE) for details.
