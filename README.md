# Redly capture

A GitHub Action that builds your app, takes a picture of every screen and puts the new ones on your project's map in [Redly](https://redly.app).

It works for web apps, Storybook, Android (Jetpack Compose) and iOS (SwiftUI). There is no secret to add: the job proves which repository it runs in with GitHub's own OIDC token.

## Use it

1. In Redly, connect the repository to your project ([how](https://redly.app/docs/connect-git)).
2. Add `redly.config.json` to the repository:

```json
{
  "stack": "web",
  "web": {
    "build": "npm run build",
    "start": "npm run start -- --port 4319",
    "url": "http://localhost:4319",
    "routes": ["/", "/pricing"]
  }
}
```

3. Add `.github/workflows/redly-screens.yml`:

```yaml
name: Redly screens
on:
  push:
    branches: [main]
  pull_request:
permissions:
  contents: read
  id-token: write
jobs:
  capture:
    runs-on: ubuntu-latest
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - uses: redly-app/capture@v1
```

For Android the job also sets up Java 17 and Gradle. For iOS it runs on `macos-15`. GitHub bills macOS minutes at a higher rate; the Mac app captures the same screens on your own Mac.

## Inputs

| Input | Default | |
|---|---|---|
| `config` | `redly.config.json` | relative to `working-directory` |
| `stack` | from the config | `web`, `storybook`, `android` or `ios` |
| `upload` | `true` | `false` only takes the pictures, for a trial |
| `screen` | empty | one screen only, by its key, like `/orders/[id]` |
| `install-browser` | `true` | `false` when the image has Chromium |
| `working-directory` | `.` | |
| `token` | empty | only for runs without GitHub's OIDC token |

Outputs: `run-id`, `channel`, `screens`, `uploaded-images`, `new-screens`, `new-versions`, `unchanged`.

A pull request from a fork gets no OIDC token, so the action takes the pictures and uploads nothing.

## What leaves the job

The pictures of the screens, and for each element its place, its name, its visible text and the file that draws it. The code itself is not sent. Values typed into fields are never read.

`dist/action.js` is built from Redly's own repository. Questions: support@redly.app
