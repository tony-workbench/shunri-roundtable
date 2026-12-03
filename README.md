# Shunri roundtable

A development tool that lets eight AI reviewers ("seats") build, review and vote on changes to the Shunri app
without anyone watching. A change is kept only when at least 7 of the 8 seats approve it. The app itself does
not need this tool.

## What you need

- A Linux machine (the "coordinator") where you can run commands as root, with Python 3.
- A non-root user on that machine who is logged in to the seat services: Claude Code, AdaL, Kylon and the
  GitHub CLI (`gh`).
- Node.js, to run the app's own tests.
- Accounts for the hosted seats: Masky and AskTheW (keys stay in files on the coordinator, see step 2).
- An n8n instance, if runs should start, keep going and stop on their own.
- An open pull request on GitHub that the roundtable pushes to.

## Set up and run

1. Copy `round.py`, `n8n-driver.json` and `site.example.json` to `/opt/shunri-v3/` on the coordinator. As root,
   copy `site.example.json` to `/etc/shunri-v3/site.json` (mode 600) and fill it in: the non-root user and its
   home folder, the Node and tool paths, the Kylon agent, room and workspace IDs, the repository, the PR number and
   branch, the name and email for the roundtable's commits, and the n8n workflow, credential and machine IDs.
   These values are kept out of the repository. `SHUNRI_V3_SITE` points to another path.
2. As root, create `/etc/shunri-v3/providers.json` (mode 600). It names the file that holds the Masky key, the
   Masky avatar, and the file that holds the AskTheW token and its project. Then sign in to AskTheW: open the
   link that `--begin` prints, sign in, and copy `code` and `state` from the address bar of the page you land on.
   ```sh
   python3 /opt/shunri-v3/round.py askthew-auth --begin
   python3 /opt/shunri-v3/round.py askthew-auth --code <code> --state <state>
   ```
3. Plan a run. `--base` is a copy of the app folder to start from, `--head` its commit, `--until` the last
   work-queue item to do (the queue is in the app's `docs/PRODUCT-DIRECTION.md`), `--hours` the time limit
   (default 6):
   ```sh
   python3 /opt/shunri-v3/round.py plan --until S4 --hours 3 --base <app-folder> --head <commit>
   ```
   Add `--fix 'S2:what to fix'` to do a fix first, or `--resume` to carry over a stopped run's unfinished work.
4. Start the run, either with n8n or by hand.
   - With n8n: every 5 minutes it runs `supervise`, which starts and restarts everything, and it stops the
     machines when the run is finished. Write the workflow with the IDs from `site.json` filled in, then import
     `driver.json` into n8n and turn it on:
     ```sh
     python3 /opt/shunri-v3/round.py n8n-workflow > driver.json
     ```
   - By hand:
     ```sh
     python3 /opt/shunri-v3/round.py supervise
     ```
   Without n8n, nothing restarts the run after a crash, and the n8n seat does not vote.
5. Follow the run:
   ```sh
   python3 /opt/shunri-v3/round.py status     # current round and the promoted build
   python3 /opt/shunri-v3/round.py metrics    # seats working, pushes, where each piece of work is
   ```
   Each round writes a `report.md` under `/var/lib/shunri-v3/rounds/<round>/`; all reports are also added to
   `/var/lib/shunri-v3/run-report.md`.
6. To give a running run more time: `round.py extend --until S8 --hours 3`. To stop the promoted build and the
   current vote: `round.py stop`.
7. After you edit the work queue table in the direction, the running queue does not change by itself. `round.py sync-queue`
   lists the differences (`metrics` also shows them as `queue_drift`); `round.py sync-queue --apply` rewrites the queue,
   keeping the status of every item whose id, goal and acceptance still match, then run `supervise` again. In the table,
   an item whose Who does not name the coding seats is taken by the coordinator itself and no seat drafts it.

## Check

From the repository root, with no network and no accounts:

```sh
python3 -m py_compile round.py
SHUNRI_V3_FAKE=1 SHUNRI_V3_ROOT="$(mktemp -d)" python3 round.py status
```

`SHUNRI_V3_FAKE=1` replaces every seat with a stand-in and keeps all state in `SHUNRI_V3_ROOT`.

## More

- [How the roundtable works](docs/ARCHITECTURE.md): seats, the task board, one piece of work, vote counting, the push guard
- [Using it for another project](docs/OTHER-PROJECTS.md): the `"project"` block of `site.json`
