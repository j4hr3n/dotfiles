---
name: pr-screenshots
description: Run a health frontend PR (fake backend for pure frontend changes, Aspire AppHost when the PR touches the backend), capture screenshots of the new behavior, and add them to the PR description. Use when the user runs /pr-screenshots or says things like "run the PR and grab screenshots", with a PR URL or number.
---

# PR screenshots

Input: a PR URL or number in the AidnAS/health repo. Output: PNGs in `.artifacts/pr<N>/` (main checkout) and the same images uploaded into the PR body with `gh pr edit --attach`.

## 1. Read the PR and pick the backend

`gh pr view <N> --json title,body,headRefName,baseRefOid,files`. Work out what behavior is new and what the body already lists as "not verified". Those are the shots worth taking. Read the changed files, not just the titles.

Pick the backend from the file list:

- **Pure frontend** (nothing under `backend/`, `common/api.yaml` or `common/schema.sql`): use the **fake backend** (step 3A).
- **Anything touching the backend** (including the OpenAPI contract): use the **Aspire AppHost** (step 3B). The fake backend cannot show server behavior (filtering, validation, access checks).

`AGENTS.md` says to always use the AppHost and never the fake backend. The user has overridden that for pure frontend PRs. Say which backend you picked and why.

## 2. Isolated worktree

Never switch the user's checkout. Use the detached-worktree pattern:

```
cd ~/dev/health
git fetch origin <headRefName>
git worktree add --detach ../health-pr<N> FETCH_HEAD
cd ../health-pr<N>/frontend && zsh -ic 'pnpm install --frozen-lockfile'
```

Use `zsh -ic` for pnpm. Plain `bash -lc` misses the npm auth from `~/.zshrc`. Reuse the worktree if `../health-pr<N>` already exists (`git -C ../health-pr<N> fetch` and check it is at the PR head).

## 3A. Fake backend (pure frontend PRs)

Other worktrees often hold 3000 and 8080 (`lsof -nP -iTCP -sTCP:LISTEN | grep -E ':(3000|8080|3100|8099)'`). Do not kill them. The fake backend hardcodes its port, so in the worktree only:

```
sed -i '' 's/const PORT = 8080;/const PORT = 8099;/' tools/fake-backend/src/index.ts
(zsh -ic 'cd tools/fake-backend && nohup pnpm dev > /tmp/fb<N>.log 2>&1 &')
(zsh -ic 'cd apps/clinical && API_URL=http://localhost:8099 SITE_URL=http://localhost:3100 MITT_AIDN_URL=http://localhost:3333 FAKE_BACKEND=true nohup pnpm exec react-router dev --port 3100 > /tmp/fe<N>.log 2>&1 &')
```

Wait until both logs show the port. Never commit the `PORT` edit (it is only in the disposable worktree). Page URL base: `http://localhost:3100`.

The fake backend is thin. Check `frontend/tools/fake-backend/src/routes/` before assuming data exists, and read the memory notes `fake-backend-service-editing-gaps` and `fake-backend-port-collision`.

- Seed data: patient `00000001-0000-4000-8000-000000000001` (Ola Nordmann) has cases `case-model-1` and `case-model-2`. Case URL: `/casehandling/patient/<patientId>/cases/<caseId>`. Side panel params live in `useCaseSidePanelParams` (`features/CaseHandling/hooks/router.ts`), for example `?settings=true`.
- Missing endpoints show as 404 or "Vi finner ikke siden". If the view needs data the fake backend lacks (to-dos, for example, have no endpoint), add a throwaway route file in the worktree (`tools/fake-backend/src/routes/00seed.ts`, plain `app.get(...)` on the Router, use `next()` fallthrough, restart the backend because `tsx watch` does not pick up new route files). Do not commit it.
- If no fake view can show the change, say so. Do not fake a screenshot.

## 3B. Aspire AppHost (PRs touching the backend)

The AppHost owns fixed ports (Postgres 5432, webapi 8881, frontend 3000), so only one can run. Check first:

```
ps aux | grep -E "Aidn.Clinical.AppHost" | grep -v grep
lsof -p <apphost-pid> | grep cwd        # which checkout is it running from?
lsof -nP -iTCP:3000 -sTCP:LISTEN
```

- **Running, from a checkout whose HEAD is the PR head** (`git -C <checkout> rev-parse HEAD` equals the PR head SHA): reuse it. Do not stop it at the end, it is the user's.
- **Running, from another commit**: stop and ask. Say which checkout and commit it runs. Do not kill it.
- **Not running**: launch it yourself from the PR worktree, and **kill it when done** (step 7).

Launching (sibling repos resolve through `AIDN_DEPS_ROOT`, default `../../../../` from the AppHost dir, which is `~/dev` from the worktree too):

```
docker ps --format '{{.Names}}' | grep aidnclinicalapphost-db-1 || (cd ../health-pr<N>/backend/app/Aidn.Clinical.AppHost && docker compose up -d)   # note whether you started it
cd ../health-pr<N>/backend/app/Aidn.Clinical.AppHost
nohup dotnet run > /tmp/apphost<N>.log 2>&1 &     # remember the PID
```

Use `dotnet run --launch-profile "migrate and import"` instead only if the DB is empty or a schema is missing (see "Troubleshooting the first run" in the AppHost README, and memory `apphost-org-service-db-setup`). Startup is slow: poll `curl -sk -o /dev/null -w '%{http_code}' https://host.docker.internal:3000/` and the Aspire dashboard (printed in the log), allow a few minutes, and the first page load after startup can sit on the logo splash for ~30s. A green resource is not proof the backend is up.

Browser base URL is `https://host.docker.internal:3000` (not localhost). Pass `--ignore-https-errors` on the first `agent-browser open`.

### Logging in

Clear cookies and localStorage to switch users: `agent-browser cookies clear`, `agent-browser eval "localStorage.clear(); sessionStorage.clear()"`. Flow: open the page, "Velg kommune" combobox, option "Voss Herad", button "Logg inn med HelseID", link "Test-IDP", fill the fødselsnummer textbox, click "Login" (or click a pre-defined person button). Use `agent-browser snapshot -i` to get refs.

- `05898597468` GRØNN VITS (Lege): clinical and patient pages. **Cannot load Gjøremål** ("Kunne ikke hente gjøremål").
- `01847199551` OPERATIV BOBLE (Saksbehandler, Systemadministrator): case handling, Gjøremål, administration. Not a health worker, so patient pages 403.

### Seeding data

The imported data is thin (Gjøremål was empty). Insert what the shots need straight into the local DB, tag it so you can remove it, and delete it at the end:

```
export PGPASSWORD=nucleus
psql -h localhost -U nucleus -d nucleus -c "..."     # compose Postgres, user/pass nucleus
```

Table definitions are in `common/schema.sql` (for example `case_record.to_do`). Look at existing rows for the tenant, organization and actor ids of the logged-in user, and copy them. Mind default UI filters hiding your rows (Gjøremål "Alle" starts with "Min avdeling" selected, which hides rows without a department). Use a marker you can delete by (a content prefix, or `created_by is null`), and strip the marker text from displayed titles before shooting. Never touch rows you did not insert.

## 4. Find a view that shows the change

Go by direct URL. Both backends: the case list filters can hide seeded cases.

## 5. Drive the browser

Use `agent-browser`. No Chrome is installed. The Playwright Chromium revision changes, so glob for it:

```
export AGENT_BROWSER_EXECUTABLE_PATH=$(ls -d ~/Library/Caches/ms-playwright/chromium-*/chrome-mac-arm64/"Google Chrome for Testing.app"/Contents/MacOS/"Google Chrome for Testing" | sort -V | tail -1)
agent-browser set viewport 1440 800
agent-browser open <url>; agent-browser screenshot <path>
```

(Older revisions used `chrome-mac*/Chromium.app/Contents/MacOS/Chromium`. If the glob matches nothing, `ls ~/Library/Caches/ms-playwright/`.)

- Measure, don't just look. For layout and scroll changes, `agent-browser eval` the rects, scrollTop/scrollHeight/clientHeight and `document.documentElement.scrollWidth` before and after. Put the numbers in the PR body. Overflow bugs show up as a child's `right` exceeding its card's `right`.
- Check the same page at a width on the other side of any breakpoint the PR touches.
- Clicking through `eval` (`element.click()`) is more reliable than `click` on cards with an `absolute inset-0` overlay or on custom checkboxes (click the `label`).
- If a layout looks off, a throwaway Vite page that renders just the component (no backend) is a quick way to measure it. Delete it afterwards.
- Read every PNG before keeping it. Drop shots that show a 404, an error banner or an empty state unrelated to the change.
- Name files `01-what-it-shows.png` in reading order. Save to `~/dev/health/.artifacts/pr<N>/`.

### Before shots

When the PR changes how something looks, take a before and an after at each viewport. Capture the after first. Then put the base files back and shoot the same flow:

```
git show <baseRefOid>:<path> > <path>   # in the worktree for 3A; in the reused checkout for a reused 3B AppHost
# wait a few seconds for HMR, shoot the before set
git checkout -- <path>                   # restore, then confirm `git status --short` is clean
```

Use the same script, data and viewport for both sets, so the only difference is the code. Name them `02-before-390.png`, `03-after-390.png`, before first. Skip a before shot that looks the same as its after. For a launched AppHost the frontend runs from the worktree, so swap files there. If the AppHost is the user's checkout, swap and restore quickly and verify it is clean.

### Redo after the PR changed

`git fetch origin <headRefName>`, `git checkout --detach FETCH_HEAD` in the existing worktree (the throwaway edits survive if the files did not change), restart the servers and retake the after set. The before shots stay valid if the base file is unchanged. Move the old PNGs to `.artifacts/pr<N>/old/` instead of deleting them.

## 6. Update the PR body

`gh pr edit --attach` (gh 2.102+, check `gh pr edit --help`) uploads images and rewrites `![alt](./file.png)` references in the body to `user-attachments` URLs. Use it:

1. Fetch the current body. Keep everything the author wrote.
2. Add a `## Screenshots` section (or fill the existing one). Say which backend the shots ran against, and what data was seeded. For a plain feature, one caption sentence plus `![alt](./file.png)` per shot, in reading order. For before and after, use the layout below.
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
3. Move claims from "Not verified" to "Validation" only if you actually checked them (and reword the sentence that listed them). State viewport sizes and measured numbers. A fake-backend run does not verify server behavior, say so.
4. If the body already has images from someone else, ask before replacing them. Replacing your own earlier set on a redo is fine.
5. Run from `.artifacts/pr<N>/` so the relative paths resolve: `gh pr edit <N> --body-file /tmp/pr<N>-body.md --attach ./01-....png --attach ./02-....png` (one `--attach` per file, each referenced in the body). Then `gh pr view <N> --json body -q .body | grep -c user-attachments` to confirm every image got a URL.

Follow the user's voice: short, blunt, no em dashes, no Claude attribution (their CLAUDE.md overrides the default PR footer).

Then call `link_pull_request` with the PR URL if the t3-code tool is available (pass `url`).

## 7. Clean up. This is not optional

Before the final reply, stop what you started and nothing else.

Always:

```
agent-browser close; pkill -f "Google Chrome for Testing"
```

Fake backend (3A):

```
pkill -f health-pr<N>
lsof -nP -iTCP -sTCP:LISTEN | grep -E ':(3100|8099)'   # must print nothing
```

Aspire (3B), only if you launched it:

```
# delete the rows you seeded, then confirm the count is back to what it was
kill <apphost-pid>; pkill -f "health-pr<N>/backend"; sleep 5
lsof -nP -iTCP -sTCP:LISTEN | grep -E ':(3000|8881)'    # must print nothing
docker compose stop    # in the AppHost dir, only if you started the compose infra
```

The AppHost spawns dotnet and node children (webapi, worker, frontend, identity services); confirm with `ps aux | grep health-pr<N>` that none remain. If you reused the user's AppHost, leave it running and only delete your seeded rows.

Say which servers are stopped. Leave the worktree. `~/dev/dotfiles/scripts/prune-pr-worktrees.sh` runs at each session start and removes `../health-pr<N>` worktrees whose PR is merged or closed (it skips dirty ones). Run it with `--dry-run` to preview. Mention the manual command (`git worktree remove --force ../health-pr<N>`) only if the PR is still open and the user wants it gone now.

## 8. Report

Tell the user: the folder (run `open` on it), the ordered file list, which backend was used and why, what was verified with numbers, what was not verified and why (fixture gaps included), that seeded rows were removed, and that the images are already uploaded to the PR body.
