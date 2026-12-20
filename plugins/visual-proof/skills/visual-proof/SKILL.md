---
name: visual-proof
description: Attach screenshots that prove a UI change to a GitHub pull request or issue. Use when asked for visual proof, before/after screenshots, or images in a PR.
---

# Visual proof

Every image you attach is a screenshot you took yourself against local seed data, and you have looked at it before it leaves the machine. An uploaded GitHub asset stays reachable after it is removed from the body, and only GitHub Support can delete it.

## 1. Pick the shots

List the screens and states the change affects: one shot per state (empty, filled, error, the dialog open). Changed UI gets a **before/after pair**; new UI gets an after shot only. Done when every user-visible change in the diff maps to a shot.

## 2. Run the app on seed data

Read the repo's `AGENTS.md`/`CLAUDE.md` for how to start the app locally and which seed logins exist. Data comes only from a generated or fixture seed. A local database can still hold a PROD dump, so confirm in the config or startup log which seed file was loaded before you capture.

Hard guardrail: screenshots the user pasted (bug reports, links to uploads) and anything from UAT, PROD or another shared environment stay out of the PR, even as the "before" picture. Reproduce the "before" state locally instead. If the user wants their own screenshot attached, they attach it themselves.

## 3. Capture

Drive the browser with the `agent-browser` skill (login, navigation, `screenshot <path>`). Keep every pair comparable: same login, route, viewport (`agent-browser set viewport 1440 900`) and the same record on both sides.

Show the change in its page: keep the navigation and the surrounding layout so the reader recognises where it is. Crop only browser chrome and empty space.

Write images to a fresh `proof/` folder in the scratchpad, never into the repo. Take "before" shots from a worktree of the base branch running its own app instance. Switching branches under the running dev server (`git switch <base>`, capture, `git switch -`) is fine only for a frontend-only diff on a clean working tree.

## 4. Inspect every image

Open each file with Read and look at it. Check for real names, HR or pay data, emails, tokens, URLs of shared environments, and anything that is not seed data. Seed data can borrow real names too (real companies, banks, brands): pick a record with a made-up name, or blur the region with Pillow (`ImageFilter.GaussianBlur` on the crop, pasted back) and look at the result again. Drop or retake any image that still fails. Done when you have viewed every file you are about to upload.

## 5. Attach

Write the full PR body to `proof/body.md`: the current body (`gh pr view <n> --json body -q .body`) plus a `## Visual proof` section that references the images by relative path. Pairs go side by side:

```markdown
| Before | After |
| --- | --- |
| ![Project list before](./before-list.png) | ![Project list after](./after-list.png) |
```

Then, from the repo (so `gh` finds the PR), upload and rewrite in one step. Give every path absolute; the `./` references inside `body.md` resolve against its own folder.

```bash
gh pr edit <n> --body-file <scratchpad>/proof/body.md \
  --attach '<scratchpad>/proof/before-list.png#Project list before' \
  --attach '<scratchpad>/proof/after-list.png#Project list after'
```

`gh` uploads each file and replaces the `./…` references with `https://github.com/user-attachments/assets/…` URLs. `gh pr create`, `gh pr comment` and `gh issue create` take `--attach` the same way.

**Fallback** when `gh pr edit --help` lists no `--attach`: upload each file yourself, then put the returned `url` into the body.

```bash
curl -X POST "https://uploads.github.com/user-attachments/assets?name=<file>.png&content_type=image/png&repository_id=$(gh api repos/{owner}/{repo} --jq .id)" \
  -H "Authorization: Bearer $(gh auth token)" -H "Accept: application/json" \
  -H "Content-Type: image/png" --data-binary @<file>.png
```

The endpoint is undocumented. If it returns 4xx, hand the files to the user to drag into the PR.

## 6. Verify

`gh pr view <n> --json body -q .body` shows only `user-attachments` URLs, no `./` paths left. Done when every planned shot appears in the body.
