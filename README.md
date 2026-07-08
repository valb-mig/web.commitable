# web.commitable

Landing page for [Commitable](https://github.com/valb-mig/app.commitable) — a mobile habit tracker built for developers.

**Live:** https://valb-mig.github.io/web.commitable

---

## About Commitable

Commitable lets you track habits the way developers track code — with a **52-week contribution grid**, daily commits, streaks, and push notifications.

| Feature | Description |
|---------|-------------|
| Contribution grid | GitHub-style 52-week heatmap per habit |
| Streak tracking | Current streak, best streak, 30-day rate, total commits |
| Daily reminders | Configurable push notifications per habit |
| External connectors | Sync commits from any HTTP endpoint via JSON contract |
| Android widget | Native home screen widget with live grid |
| Local-first | All data on-device via AsyncStorage, no account needed |

Built with **React Native + Expo** (app) and **Kotlin** (Android widget).

→ App repo: [app.commitable](https://github.com/valb-mig/app.commitable)

---

## This repo

Single-file static landing page — no build step, no dependencies.

```
web.commitable/
└── index.html   # self-contained HTML + CSS + JS
```

### Running locally

```bash
# any static server works
npx serve .
# or just open index.html directly in the browser
```

### Deploying

Hosted on **GitHub Pages** from the `master` branch root. Any push to `master` updates the live site automatically.

---

## License

[MIT](https://github.com/valb-mig/app.commitable/blob/main/LICENSE.md)
