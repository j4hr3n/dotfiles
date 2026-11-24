---
name: pr-screenshots
description: Run a health frontend PR against the fake backend, capture screenshots of the new behavior, and add room for them in the PR description. Use when the user runs /pr-screenshots or says things like "run the fake backend with this PR and grab screenshots", with a PR URL or number.
---

# PR screenshots

Input: a PR URL or number in the AidnAS/health repo. Output: PNGs in `.artifacts/pr<N>/` (main checkout) and the same images uploaded into the PR body with `gh pr edit --attach`. Frontend only. If the PR needs the real backend, say so and stop.

## 1. Read the PR

`gh pr view <N> --json title,body,headRefName,files`. Work out what behavior is new and what the body already lists as "not verified". Those are the shots worth taking. Read the changed files, not just the titles.

## 2. Isolated worktree

Never switch the user's checkout. Use the detached-worktree pattern:

```
cd ~/dev/health
git fetch origin <headRefName>
git worktree add --detach ../health-pr<N> FETCH_HEAD
cd ../health-pr<N>/frontend && zsh -ic 'pnpm install --frozen-lockfile'
```

Use `zsh -ic` for pnpm. Plain `bash -lc` misses the npm auth from `~/.zshrc`. Reuse the worktree if `../health-pr<N>` already exists (`git -C ../health-pr<N> fetch` and check it is at the PR head).

## 3. Start the servers on free ports

Other worktrees often hold 3000 and 8080 (`lsof -nP -iTCP -sTCP:LISTEN | grep -E ':(3000|8080|3100|8099)'`). Do not kill them. The fake backend hardcodes its port, so in the worktree only:

```
sed -i '' 's/const PORT = 8080;/const PORT = 8099;/' tools/fake-backend/src/index.ts
(zsh -ic 'cd tools/fake-backend && nohup pnpm dev > /tmp/fb<N>.log 2>&1 &')
(zsh -ic 'cd apps/clinical && API_URL=http://localhost:8099 SITE_URL=http://localhost:3100 MITT_AIDN_URL=http://localhost:3333 FAKE_BACKEND=true nohup pnpm exec react-router dev --port 3100 > /tmp/fe<N>.log 2>&1 &')
```

Wait until both logs show the port. Never commit the `PORT` edit (it is only in the disposable worktree).

## 4. Find a view that shows the change

The fake backend is thin. Check `frontend/tools/fake-backend/src/routes/` before assuming data exists, and read the memory notes `fake-backend-service-editing-gaps` and `fake-backend-port-collision`.

- Seed data: patient `00000001-0000-4000-8000-000000000001` (Ola Nordmann) has cases `case-model-1` and `case-model-2`. Case URL: `/casehandling/patient/<patientId>/cases/<caseId>`. Side panel params live in `useCaseSidePanelParams` (`features/CaseHandling/hooks/router.ts`), for example `?settings=true`.
- The case list filters can hide seeded cases. Go by direct URL.
- Missing endpoints show as 404 or "Vi finner ikke siden". If the view needs data the fake backend lacks, add a throwaway route file in the worktree (`tools/fake-backend/src/routes/00seed.ts`, use `next()` fallthrough, restart the backend because `tsx watch` does not pick up new route files). Do not commit it.
- If no fake view can show the change, say so. Do not fake a screenshot.

## 5. Drive the browser

Use `agent-browser`. No Chrome is installed, so:

```
export AGENT_BROWSER_EXECUTABLE_PATH=$(ls -d ~/Library/Caches/ms-playwright/chromium-1178/chrome-mac*/Chromium.app/Contents/MacOS/Chromium | tail -1)
agent-browser set viewport 1440 640
agent-browser open <url>; agent-browser screenshot <path>
```

- Measure, don't just look. For layout and scroll changes, `agent-browser eval` the scrollTop/scrollHeight/clientHeight of the containers before and after. Put the numbers in the PR body.
- Check the same page at a width on the other side of any breakpoint the PR touches.
- Cards often have an `absolute inset-0` overlay button. If `click` reports "covered by", click via `document.elementFromPoint` on the heading.
- Read every PNG before keeping it. Drop shots that show a 404 or empty state unrelated to the change.
- Name files `01-what-it-shows.png` in reading order. Save to `~/dev/health/.artifacts/pr<N>/`.

### Before shots

When the PR changes how something looks, take a before and an after at each viewport. Capture the after first. Then put the base file back in the worktree, wait a few seconds for HMR, shoot the same flow, and restore:

```
git show <base-sha>:frontend/<path> > <path>   # base-sha is the PR's parent commit
# shoot the before set
git checkout -- <path>
```

Use the same script, data and viewport for both sets, so the only difference is the code. Name them `02-before-390.png`, `03-after-390.png`, before first. Skip a before shot that looks the same as its after.

### Redo after the PR changed

`git fetch origin <headRefName>`, `git checkout --detach FETCH_HEAD` in the existing worktree (the throwaway edits survive if the files did not change), restart the servers and retake the after set. The before shots stay valid if the base file is unchanged. Move the old PNGs to `.artifacts/pr<N>/old/` instead of deleting them.

## 6. Update the PR body

`gh pr edit --attach` (gh 2.102+, check `gh pr edit --help`) uploads images and rewrites `![alt](./file.png)` references in the body to `user-attachments` URLs. Use it:

1. Fetch the current body. Keep everything the author wrote.
2. Add a `## Screenshots` section (or fill the existing one). For a plain feature, one caption sentence plus `![alt](./file.png)` per shot, in reading order. For before and after, use the layout below.
   ```
   ## Screenshots

   ### 390 wide

   **Before.** What looks wrong. One sentence.

   ![Before at 390 wide](./02-before-390.png)

   **After.** What changed. One sentence.

   ![After at 390 wide](./03-after-390.png)

   ### 320 wide
   ...
   ```

   One `###` per viewport or state, **Before** then **After** in bold, each with its own sentence and its own image. Stack them, no side-by-side table: narrow shots shrink to nothing next to each other. If a shot has no before, label it **After** only. Say in the caption when a shot shows only the done state, or only one of several rows.
3. Move claims from "Not verified" to "Validation" only if you actually checked them. State viewport sizes and measured numbers.
4. If the body already has images, ask before replacing them.
5. Run from `.artifacts/pr<N>/` so the relative paths resolve: `gh pr edit <N> --body-file /tmp/pr<N>-body.md --attach ./01-....png --attach ./02-....png` (one `--attach` per file, each referenced in the body). Then `gh pr view <N> --json body -q .body | grep user-attachments` to confirm every image got a URL.

Follow the user's voice: short, blunt, no em dashes, no Claude attribution (their CLAUDE.md overrides the default PR footer).

Then call `link_pull_request` with the PR URL if the t3-code tool is available.

## 7. Clean up. This is not optional

Before the final reply:

```
agent-browser close
pkill -f health-pr<N>
lsof -nP -iTCP -sTCP:LISTEN | grep -E ':(3100|8099)'   # must print nothing
```

Say the servers are stopped. Leave the worktree. `~/dev/dotfiles/scripts/prune-pr-worktrees.sh` runs at each session start and removes `../health-pr<N>` worktrees whose PR is merged or closed (it skips dirty ones). Run it with `--dry-run` to preview. Mention the manual command (`git worktree remove --force ../health-pr<N>`) only if the PR is still open and the user wants it gone now.

## 8. Report

Tell the user: the folder (run `open` on it), the ordered file list, what was verified with numbers, what was not verified and why (fixture gaps included), and that the images are already uploaded to the PR body.
