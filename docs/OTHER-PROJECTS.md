# Using the roundtable for another project

Everything specific to Shunri comes from the optional `"project"` block of `site.json`. Leave it out and the
roundtable runs on Shunri's defaults.

To point it at another project:

1. Add a `"project"` block to `site.json` with the project's own values (keys below; every key is optional).
2. Put the project's direction file, with a `## Work queue` table whose ids start with `queue_prefix`, in the app tree.
3. Use a new `slug` and `state_root`, so state, records and proposal names do not mix with another run.

| Key | Default | Used for |
|---|---|---|
| `name` | `Shunri` | prompts, records, commit messages |
| `slug` | `shunri-v3` | names of records, proposals, invocations, user agents, and the `/etc` and `/opt` folders |
| `state_root` | `/var/lib/<slug>` | where run state is kept |
| `direction_path` | `docs/PRODUCT-DIRECTION.md` | the direction file in the app tree |
| `queue_prefix` | `S` | work item ids (`S1`, `S2`, ...) |
| `queue_last` | `8` | last item number quoted in prompts (`S1-S8`) |
| `protected_paths` | `["docs/PRODUCT-DIRECTION.md", "AGENTS.md", ".gitignore"]` | the owner's files no round may rewrite (the direction file is always included) |
| `seat_readonly_files` | `["server.mjs", "calendar-service.mjs", "package.json", "scripts/", "assets/"]` | files coding seats may not change |
| `entry_file` | `app/server.mjs` | started by the isolated boot check (`server.mjs` means the same) |
| `static_dir` | `""` (the app root) | the folder the entry file serves as static files; the boot check requests the `.html`, `.js`, `.mjs` and `.css` files directly in it, by their paths relative to that folder |
| `test_command` | `node --test` | the app's tests |
| `prelint_project` | the value of `name` | the Prelint project whose decision ledger Claude may read |
| `product_description` | `Shunri scheduling app` | how prompts describe the app |
| `health_path` | `/api/calendar/status` | the app's health URL for the boot check and the watchdog |
| `direction_contents` | `goal, current gaps, default rescheduling rules, work queue` | how prompts describe the direction file |
| `spec_goal` | `the user picks a task and gives it a new time; one proposal, Yes / Try another / Cancel.` | the product goal quoted in prompts |
| `walkthrough_task` | `rescheduling one task` | what Masky walks through as a first-time user |
| `guard_extra_patterns` | `[]` | extra push-guard rules: a regex, or `{"rule": "name", "regex": "..."}` |
| `guard_allowed_emails` | `[]` | extra addresses or domains the push guard allows |

`SHUNRI_V3_SITE` (the `site.json` path) and the other `SHUNRI_V3_*` environment names stay the same for every project.
`boot_check` in `round.py` also expects Shunri's calendar status fields; check it for a project whose health endpoint
answers differently.
