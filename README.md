# String-to-VS-Code-theme util

Type a project name, get a VS Code theme as a `settings.json` snippet. The same name always gives the same colors, on every machine, so a dozen open project windows are easy to tell apart.

It is one self-contained web page: no framework, no server, no external fonts or scripts. It is built to `dist/index.html` and published with GitHub Pages.

Not affiliated with VS Code. This is just something a random person built for fun, and it is very vibe coded. The asterisk in the page title says the same snippet may also work in other editors built on VS Code, with results that may vary.

## What it does

- Turns any text into a palette designed in OKLCH and gamut-mapped to sRGB hex, which is the only color format VS Code themes accept.
- Takes a **color** in the name field and uses its hue, with no comment. A **?** next to the field label lists everything you can type and how a color is used. Grays, white and black have no hue, but they are used as the colors they are: they give a neutral theme (gray surfaces and bars, light with dark text or dark with light text, and only the syntax colors keep any color). Accepted: CSS color names (`teal`, `tomato`, `rebeccapurple`, any case, also spaced or hyphenated like `dark red`), hex (`#ff6600`, `#f60`, and with alpha `#ff6600cc`, which is ignored), Tailwind colors (`sky`, `emerald-600`; a bare family is its 500 shade, and CSS wins for names both have, so `red` is CSS red and `red-500` is Tailwind), and `rgb()`, `hsl()`, `hwb()` and `oklch()`. Bare hex digits like `ff6600` are not accepted, because `facade` and `bad` are words. The hue is the color's, and the title, activity and status bars use its brightness too: a dark color (`teal`, `navy`) gets light text on the bars, and a light one (`gold`, `yellow`, `sky-300`) keeps a bright bar and gets dark text instead. Every other text color is fitted for contrast, so the editor itself is not literally that color. The same color gives the same theme however it is typed (`Tomato`, `#FF6347`, `rgb(255 99 71)`). Grays and near-whites (such as `gray`, `white`, `ivory`, `rgb(128 128 128)`) have no hue, so they are treated like any other string.
- Colors the **title bar, activity bar (left icon strip) and status bar** with one shared accent. This is the part that makes windows recognizable, so it is always on. About a third of names get a bright bar with dark text (pastel to vivid), the rest a deep bar with light text, so windows vary in more than hue.
- Optionally colors the side bars, the coding palette, the panel and terminal, or everything.
- Can generate a **dark and a light version** of everything except that frame. The snippet then follows whichever theme you use, including when your OS switches between light and dark.
- Shows a live preview of a VS Code window (with hover colors), including simulated color-vision deficiencies.
- Reports every contrast check on the final hex values.

### Contrast and accessibility targets

| Kind of pair | Target |
| --- | --- |
| Body text (editor text, selected rows, active tab) | 7 : 1 |
| Other text (syntax colors, secondary text, status bar) | 4.5 : 1 |
| Non-text (cursor, focus ring, input border, inactive icons) | 3 : 1 |

The six syntax colors are chosen, deterministically per name, from the hue arrangement that stays most distinguishable for normal vision and for protanopia, deuteranopia and tritanopia (Machado et al. 2009 simulation). The page lists every check; the unit tests assert that all of them pass for 3,000+ generated themes.

## Using the generated snippet

The snippet is meant for **workspace settings**, so each project gets its own colors.

1. Open the project folder in VS Code.
2. Run **Preferences: Open Workspace Settings (JSON)** from the Command Palette. This opens `.vscode/settings.json` and creates it if needed.
3. Paste the snippet inside the existing outer braces. For an empty file, tick "Include outer { }" first. In a `.code-workspace` file, paste it inside the `"settings"` object.
4. Save. The colors apply to that project's window only.

**Copy link to this page** (beside Copy snippet) copies the address of the page with the name and every option in the `#` part, so opening it brings the same setup back. The snippet itself is plain JSON with no link in it.

`.vscode/settings.json` is often committed. If you do not want teammates to get the colors, add it to `.git/info/exclude` or your global gitignore.

### Options

The frame (title bar, activity bar, status bar) is always included.

| Option | Default | What it colors | Keys |
| --- | --- | --- | --- |
| Color the side bars | on | Explorer and Search on the left, and the Chat bar on the right (VS Code paints the secondary side bar with the same `sideBar.*` keys), including list rows | 20 |
| Color the coding palette | off | Editor background, tabs, breadcrumbs, widgets, plus syntax token rules and, optionally, semantic token rules | 38 + rules |
| Color the panel and terminal | off | The bottom panel (Terminal, Problems, Output) and the terminal's 16 ANSI colors and cursor | 25 |
| Color everything | off | All of the above plus buttons, inputs, badges, command palette, links, focus ring and scrollbars | 130 total |
| Match light and dark themes | on | Keeps the frame fixed and gives everything else a dark and a light version | |

With matching on, the snippet uses VS Code's theme-scoped blocks. `"[*Dark*]"` applies to any theme whose id contains `Dark` (Dark 2026, Dark Modern, Dark+, Solarized Dark and so on), and `"[*Light*]"` to any theme containing `Light`. Themes with neither word get just the frame. With matching off, the snippet is a single version (Auto, Dark or Light); only "Color everything" can also set a base theme, and only with matching off, because pinning one theme would defeat matching.

Colors for areas you do not pick are left to your own theme. The preview draws those areas like Default Dark or Light Modern as a stand-in.

### The link keeps your setup

The page keeps its inputs in the URL fragment, so a link recreates a setup exactly. Only inputs that differ from the defaults are written, and outputs never are.

```
#my-project                     a project name
#my-project--dark--editor       name plus options, separated by a double hyphen
#--panel--no-explorer           default name with options
#--s-<base32>                   a name that cannot be written plainly (capitals, spaces, unicode)
```

Tokens: `dark` `light` (theme brightness or preview mode), `protan` `deutan` `tritan` `gray` (preview vision), `no-explorer`, `editor`, `panel`, `everything`, `no-adapt` (turn matching off), `no-base`, `no-semantic`, `braces`, `blank` (empty name). Only a plain `#name` shape is used (letters, digits, hyphens) because that is all the Claude artifact host passes through, and links work in both places.

## How the colors are made

1. **Hash.** The trimmed name, lowercased (so `Food` and `food` are the same theme), goes through FNV-1a with a murmur3 finalizer to a 32-bit number. Two more hashes of the name (prefixed with control characters) drive the small lightness and chroma variations and seed a small PRNG (mulberry32).
2. **Hue and brightness.** The first hash gives the hue (0 to 359). Auto mode picks dark or light from the second hash (about 62% dark). If the text is a color (name, hex, Tailwind color or color function), it is never hashed as text: its OKLCH hue is used instead (a gray, white or black has none and gives a neutral theme, see below), and the three hashes are taken over the canonical sRGB hex, so `Tomato`, `tomato`, `#FF6347` and `rgb(255 99 71)` are one theme. The hue comes from the color. If the color is light (OKLCH lightness of at least 0.6, which is where white text on it would fall under 4.5:1), the frame bars use its lightness (capped at 0.93) and its chroma with dark text, and hover and pressed states go a step darker; otherwise they are dark with light text. Strings that are not colors (and grays) take the bright branch for about 35% of names, chosen by a separate hash so no other color moves. Either way the contrast fitting below still holds for every pair, and the frame is still identical in dark and light builds.
3. **Design in OKLCH.** Surfaces, text and accents are placed by lightness and chroma, then gamut-mapped by lowering chroma at fixed lightness and hue until the color fits sRGB.
4. **Fit to contrast.** Each text color starts at a target lightness and moves toward the text direction in small steps until it meets its target on every surface it can appear on, measured on the final hex values.
5. **Frame is mode-independent.** The accent behind the title bar, activity bar and status bar is built without looking at light or dark, so it is identical in both versions. A unit test checks this for every name. Whether the bar is bright (dark text) or deep (light text) is also decided without looking at the mode: a typed color decides it by its own lightness (0.6 or more is bright), and any other string by its own hash (`BRIGHT_SHARE`, about 35%, at a lightness from 0.64 to 0.88). Only the frame keys depend on it.

Because everything is plain arithmetic on the name, the output is the same on every machine. A golden snapshot test pins this down, see [Changing the algorithm](#changing-the-algorithm).

## Repository layout

```
.
├── src/
│   ├── engine.js            pure engine: string -> theme, snippet builder, URL codec (no DOM)
│   └── template.html        the page: markup, CSS and the inline UI script
├── scripts/
│   ├── build.js             template + engine -> dist/index.html (one file)
│   ├── gen-tailwind.js      prints the Tailwind palette table for src/engine.js from the tailwindcss package
│   ├── serve.js             tiny static server for dist/, used by Playwright
│   └── update-golden.js     regenerates tests/fixtures/golden.json
├── tests/
│   ├── unit/                node:test files, run by bun test: themes, snippets, URL codec, color input, random-word list, golden snapshot
│   ├── e2e/                 Playwright: app behavior, layout, post-deploy smoke test
│   ├── helpers/             shared test code (word generator, golden computation)
│   └── fixtures/golden.json pinned output for 50 names
├── .github/
│   ├── workflows/ci.yml     verify -> deploy -> smoke
│   └── dependabot.yml       weekly updates for actions and dev deps, 7-day cooldown
├── playwright.config.js
├── bunfig.toml              Bun settings (supply-chain guards)
├── bun.lock                 lockfile (text)
├── package.json             pins Bun 1.5.0 via "packageManager" and "engines"
├── CLAUDE.md                guidance for AI assistants and contributors
└── README.md
```

`dist/`, `node_modules/`, `playwright-report/` and `test-results/` are generated and git-ignored.

## Requirements

| Tool | Version | Pinned in |
| --- | --- | --- |
| Bun | 1.5.0 | `packageManager` and `engines` in `package.json` |
| Playwright | 1.65.2 | `package.json`, `bun.lock` |

Bun is the only runtime and package manager: there is no Node.js or pnpm anywhere in this repo, in CI or in the scripts. Install Bun 1.5.0 with `curl -fsSL https://bun.sh/install | bash -s "bun-v1.5.0"` (other methods are on [bun.sh](https://bun.sh)). Bun does not check the pinned version for you, so `bun --version` is worth a glance; CI fails if it differs from `packageManager`.

Playwright's test runner runs on Bun too (`bunx --bun playwright ...`; the `--bun` has to come before the name, otherwise Bun hands the command to Node). Playwright's watch mode does not work on Bun.

Use `bun run <script>` for the scripts in `package.json`: plain `bun build` and `bun test` are Bun's own bundler and test runner, not this project's `build` and `test` scripts.

### Supply-chain guards

`bunfig.toml` holds two, each commented where it is set:

- `minimumReleaseAge = 604800`: Bun does not resolve a version published less than 7 days ago, transitive ones included (checked: with this setting `bun add @playwright/test@1.66.1`, then 3 days old, fails with "blocked by minimum-release-age"; a version older than 7 days installs). `minimumReleaseAgeExcludes` lists exemptions: `"name"` exempts every version, `"name@1.2.3"` only that one. `@playwright/test` pins exact versions of `playwright` and `playwright-core`, so letting a fresh Playwright in early takes three entries.
- `ignoreScripts = true`: no lifecycle scripts run, for the project or any dependency, even one listed in `trustedDependencies` (checked with a local package that has a postinstall). None of this affects the tests: the only dependency is `@playwright/test`, and `bun run playwright:install` runs as an explicit command, not as an install script.

`.github/dependabot.yml` has a matching 7-day `cooldown` for both ecosystems: Bun's rule does not apply to the pinned GitHub Actions, and Dependabot's own default cooldown is only 3 days, which would open pull requests that the 7-day rule then refuses to install. Security updates skip the cooldown, so a fresh security fix for a package under 7 days old needs exact-version entries in `minimumReleaseAgeExcludes`.

What Bun cannot do, compared with the pnpm setup this project used before:

- No equivalent of pnpm's `trustPolicy: no-downgrade` (fail when a package's publish trust level drops).
- No `engineStrict`: Bun does not refuse to run on another version. The CI version check and this README are the only guard.
- No way to fail when the registry gives no publish time; a version without one passes the age rule.
- The age rule applies when Bun resolves a version. Versions already written to `bun.lock` are not re-checked, so a lockfile that arrives from a merge or a hand edit skips it. Review lockfile changes in pull requests.

`bun audit` checks the lockfile against known advisories.

## Getting started

```sh
bun install
bun run playwright:install     # downloads Chromium (and system libraries on Linux) for the e2e tests
bun run build                  # writes dist/index.html
bun run serve                  # http://127.0.0.1:4173/   (or just open dist/index.html)
```

There is no dev server or watch mode on purpose: the page is one file, and `bun run build` takes well under a second.

## Commands

| Command | What it does |
| --- | --- |
| `bun run build` | Builds `dist/index.html`. `BUILD_ID=<sha> bun run build` stamps the build into `<meta name="build">`. |
| `bun run serve` | Serves `dist/` at `http://127.0.0.1:4173/` (`PORT=...` to change). |
| `bun run test` | Everything CI runs: unit tests, build, end-to-end tests. |
| `bun run test:unit` | Bun's test runner on `tests/unit/*.test.js`, in parallel and with a 120 s per-test limit, because Bun's default is 5 s and the sweep tests take longer (about 40 s on two cores). |
| `bun run test:e2e` | Builds, then runs all Playwright specs against the built page (about 65 s on two cores). |
| `bun run test:smoke` | Only the smoke spec. With `BASE_URL` set it tests a live site instead of the local build. |
| `bun run golden:update` | Rewrites `tests/fixtures/golden.json`. Read [Changing the algorithm](#changing-the-algorithm) first. |
| `bun run playwright:install` | Installs Playwright's Chromium. |

Useful Playwright variations:

```sh
bunx --bun playwright test -g "panel"        # tests whose title matches
bunx --bun playwright test --headed          # watch it run
bunx --bun playwright show-report            # open the last HTML report (CI uploads it as an artifact, but only when a run fails)
CHROME_PATH=/usr/bin/google-chrome bunx --bun playwright test   # use an installed Chrome instead of the downloaded one
```

## Tests

| Suite | Covers |
| --- | --- |
| `tests/unit/themes.test.js` | Every contrast check passes for 3,900+ themes (1,500 names, all 148 CSS color names, every Tailwind shade, color functions and a hex sweep, dark and light). All colors are `#rrggbb`. Determinism. Color-blind separation floors. Option groups exist and do not overlap. The frame is identical in dark and light. |
| `tests/unit/snippet.test.js` | The snippet is plain JSON (no comment, no link). Each option adds exactly its keys and nothing else, with and without matching. Scoped `[*Dark*]` and `[*Light*]` structure. The snippet does not depend on the preview mode. Brace and base-theme switches. |
| `tests/unit/url.test.js` | The URL codec: defaults, readable tokens, base32 names, reserved names, 2,000 random round-trips, damaged links. |
| `tests/unit/words.test.js` | The "Try a random word" list (read from `src/template.html`): unique, clean, includes the coffee names and plenty that give a bright bar, every word passes every contrast target and survives the URL round trip. |
| `tests/unit/colors.test.js` | Color input: the 148-name table and the Tailwind table, what parses and what does not (names with separators, hex with alpha, Tailwind shades, `rgb()` `hsl()` `hwb()` `oklch()`), hue follows the color, the same color gives the same theme however typed, grays fall back to the hash, every named color and Tailwind shade and a hex sweep pass every contrast target. |
| `tests/unit/golden.test.js` | A snapshot of 50 names (ten of them colors) (colors, token rules, three snippet variants) so a code change cannot silently recolor existing windows. |
| `tests/e2e/app.spec.js` | The page in a real browser: typing, links, every option, locking under "Color everything", light and dark controls, color-blind filters, Copy, the "Why?" popup, the "What can I type?" popup and the "VS-Code*" note (mouse, keyboard, touch, and that every example they show behaves as written), the not-affiliated note, every "Try a random word" pick, that typed colors give the same snippet however they are written, and that the engine's color-name table and its `rgb()` `hsl()` `hwb()` `oklch()` parsing match the browser's own, no network requests beyond the page, no console errors. |
| `tests/e2e/layout.spec.js` | Two-column layout with the pinned preview, stacked layout on tablet and phone, no horizontal scrolling from 320 px to 1920 px. |
| `tests/e2e/smoke.spec.js` | Runs against a live URL after deploy. See below. |

## CI/CD

`.github/workflows/ci.yml` has three jobs:

```
pull request ──► verify
push to main ──► verify ──► deploy ──► smoke
```

- **verify** ("Build and verify"): installs Bun (the version from `packageManager`) and checks it, installs with `--frozen-lockfile`, runs the unit tests, builds with `BUILD_ID` set to the commit SHA, installs Chromium, runs the Playwright suite, and (on main only) packages `dist/` for Pages. The HTML report and the traces and screenshots are uploaded as artifacts only when a step fails; a green run uploads nothing.
- **deploy**: runs only on main, only if `verify` passed (`needs: verify`). It publishes the exact `dist/` that was just tested, never a rebuild.
- **smoke**: runs only after `deploy`. It opens the live URL and checks that the page serves the build that was just deployed (`<meta name="build">` equals the commit SHA, polled for up to two minutes while Pages catches up), that it loads with no errors or foreign requests, and that it produces exactly the same snippet as the engine in `src/`, and that Copy link to this page copies the real deployed address. That last check proves "same name, same colors" in production, not only in source.

Every action in the workflow is pinned to a full commit SHA, with the release version in a comment (`uses: actions/checkout@<sha> # v7.0.1`), so a moved or compromised tag cannot change what runs. Dependabot opens a weekly PR that updates the SHA and the comment together, and that PR goes through the same `verify` job as any other.

### Publishing to GitHub Pages

One-time setup:

1. Create the repo and push (the repo name can be anything):
   ```sh
   git init -b main
   git add .
   git commit -m "Initial commit"
   gh repo create string-to-vscode-theme --public --source=. --push
   ```
   Without the GitHub CLI, create an empty repo on github.com, then `git remote add origin <url>` and `git push -u origin main`. GitHub Pages needs a public repo on the free plan; private repos need a paid plan.
2. In the repo go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**. (Or: `gh api -X POST repos/<owner>/<repo>/pages -f build_type=workflow`.) Do this before the first run, or the deploy job fails with a "Pages not enabled" or 404 error. If it does, enable Pages and use **Actions → CI and deploy → Re-run all jobs**.
3. Watch **Actions → CI and deploy**. When all three jobs are green, the site is at `https://<owner>.github.io/<repo>/`, also shown on the `deploy` job and on the repo's **Deployments** panel.
4. Put that URL in the repo's "About" box and at the top of this README.

After that, every push to `main` that passes verification is published automatically. You can also start a run by hand from the **Actions** tab (**Run workflow**) on `main`.

Recommended: protect `main`. In **Settings → Rules → Rulesets** (or Branches → Branch protection) require a pull request and the status check **Build and verify**. The check name only appears in the picker after it has run once. This turns the verification into a gate that nothing reaches `main` without.

The page uses no external files and no absolute paths, so it works at `https://<owner>.github.io/<repo>/` (a project site) and at a custom domain alike. For a custom domain, add it under **Settings → Pages**; the smoke test follows the `page_url` that deploy reports.

### Rolling back

Pages has no rollback button of its own. If a bad build gets out (the smoke job turns red), revert and push:

```sh
git revert <bad-commit-sha>
git push
```

The pipeline verifies and redeploys the previous state. If two pushes land within a couple of minutes, the earlier run's smoke job can fail because the live site already shows the later build. Look at the latest run.

## Changing the algorithm

Colors are the product. Anything that changes the hex output of any name recolors every window people already use, so treat it as a breaking change.

- Do not change `hash32`, the `buildTheme` formulas or constants, or a key group casually.
- If you must, run `bun run test:unit`, watch `golden.test.js` fail, run `bun run golden:update`, **read the diff of `tests/fixtures/golden.json`** (each changed line is a color that moved), and say in the PR that the output changes.
- Adding a new option that is off by default changes no existing output, so the golden entries stay the same. Adding keys to an existing group does change the "allAreas" and "everything" snippet hashes, which is meant to be noticed and acknowledged with `bun run golden:update`.

Adding an option touches several places; `CLAUDE.md` has the checklist.

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| `bun: command not found`, or a different Bun version | Install Bun 1.5.0 (see [Requirements](#requirements)). Bun does not enforce the pinned version locally; CI does. |
| `blocked by minimum-release-age` when adding or updating a package | That version is under 7 days old. Wait, or add an exact-version entry to `minimumReleaseAgeExcludes` in `bunfig.toml` and delete it once the version is 7 days old. |
| `bun test` fails with "timed out after 5000ms" | You ran Bun's default timeout. Use `bun run test:unit`, which sets 120 s. |
| `bun build` or `bun test` did not run the project's scripts | Those are Bun's own commands. Use `bun run build` and `bun run test`. |
| Playwright says the browser is not installed | `bun run playwright:install`, or set `CHROME_PATH` to an installed Chrome or Chromium. |
| Playwright fails on missing system libraries (Linux) | `bun run playwright:install` runs with `--with-deps` and may need `sudo`. |
| Port 4173 already in use | `PORT=4180 bun run serve`; for tests, stop the other server (locally Playwright reuses a running one). |
| Deploy job: `Failed to create deployment (status: 404)` or "Pages not enabled" | Set **Settings → Pages → Source** to **GitHub Actions**, then re-run the jobs. |
| Smoke job: "the live site is not serving the new build yet" | Pages was slow, or a newer push already replaced this build. Re-run the smoke job, or check the latest run. |
| `golden.test.js` fails | Output changed. Intended: `bun run golden:update` and review. Not intended: fix the code. |
| `bun install --frozen-lockfile` fails in CI | `package.json` and `bun.lock` disagree. Run `bun install` locally and commit the lockfile. |

## License

None yet. Add a `LICENSE` file before accepting outside contributions.
