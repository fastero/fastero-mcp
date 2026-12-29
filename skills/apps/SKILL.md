---
name: apps
description: Hosts Streamlit, Gradio, Dash, Flask and FastAPI apps behind a team's login, keeps a bot running, and runs notebooks and Python scripts on Fastero's machines, now or on a schedule such as every morning at 7, so they do not depend on anyone's own computer; the organisation's Secrets reach them as environment variables. Use when someone wants to deploy, host or share a Python web app with their team; run a bot day and night; run a Python script, a report generator or a notebook every morning, every hour or on a cron timetable; keep an app or a job running without their laptop; email a notebook's results on a schedule; or find out why an app, a script or a notebook failed and fix it. Works through the Fastero connector.
---

# Streamlit apps, notebooks and scheduled Python in Fastero

All of this runs on Fastero's machines and uses compute while it runs. `fastero_list_projects` gives the
projectId each tool takes.

Pick by what people do with it: an app for something they use in the browser, or a bot that keeps running; a
notebook for analysis they read in place; and a Python project for a repeatable job with its own log.

## Host an app

1. `fastero_create_streamlit_app` with all the app's files. The top-level `app.py` is what runs, and
   `requirements.txt` lists extra packages. It is created stopped. An `app.py` that imports gradio, dash, flask or
   fastapi runs as that kind of app, and one that imports none of them nor streamlit, such as a bot, runs as a
   program with no page.
2. Passwords and API keys belong in Secrets, which the app reads as environment variables, not in its files.
   `fastero_create_secret` sets one for a project or for the whole organisation; only organisation Owners and
   Admins can. A saved connection needs no password in the app: the person picks it with **Database** on the app's
   toolbar in Fastero.
3. `fastero_run_streamlit_app` starts it. `fastero_get_streamlit_app` shows `running` once it is up (about 12
   seconds, a few minutes when it has packages to add), or `errorMessage` saying why it did not start.
   `fastero_get_streamlit_app_logs` has the start-up output, with any package that could not be added.
4. Give the person `viewerUrl`, where signed-in members of the project open it. Apps have no public link: to add
   people, `fastero_invite_to_project`, which waits until a signed-in Owner or Admin confirms it at the
   `confirmUrl` it returns.
5. To change it, `fastero_write_streamlit_file` changes one file and `fastero_replace_streamlit_files` replaces
   them all, deleting any file it leaves out. A running app picks up code in about 5 seconds; a changed
   `requirements.txt` applies on the next start.

An idle app sleeps, after 10 minutes by default, and starts again in about 15 seconds when someone opens it.
`fastero_set_streamlit_always_on` keeps it running so nobody waits. Always-on is a paid-plan feature: without a
paid plan the tool says so and names the billing page.

## Notebooks

- `fastero_create_notebook`, then `fastero_write_notebook` with the cells: Python, markdown, and SQL cells whose
  rows become a pandas DataFrame for the cells after them (metadata `custom_type: 'sql'`, `connId` and
  `variableName`). With `dataframes: true` in place of `connId`, a SQL cell queries the DataFrames made by the cells
  above it, by name, with DuckDB in the notebook's own Python.
- `fastero_run_notebook` runs it as last saved and answers at once with a runId. `fastero_get_notebook_run`
  reports how the run went, and `fastero_read_notebook` has the outputs once it has finished.
- `fastero_schedule_notebook` runs it on a timetable, at most every 15 minutes, and emails a good run's last output to
  the members of the organisation it lists.
- `fastero_pin_notebook_cell` makes a dashboard widget from a cell's result, which follows the notebook's latest
  run.

## Python scripts

- `fastero_create_python_project` starts a project with `main.py` and an entrypoint `main`;
  `fastero_write_python_file` writes its files.
- `fastero_run_python_project` runs an entrypoint now. `fastero_list_python_runs` follows the run, and
  `fastero_get_python_run_log` reads what it printed once it has finished.
- `fastero_set_python_schedule` runs an entrypoint on a cron timetable, read in the `timezone` given, or UTC when none
  is. With `startAfter` in place of `schedule`, it runs each time another script or a notebook finishes without an
  error, so a script that needs another's result does not guess how long that one takes.
- The same tool sets what happens around a run: `retries` tries a failed one again, `emails` and `slackChannel` send
  the pictures a run saves in `outputs/`, `goodRun` says in words what a good run looks like and has each one checked
  against them, and `monthlyLimit` pauses the script until the 1st once its runs have cost that much.
- A scheduled run that fails, or does not start on time, is reported to the person by email and in Fastero.

## When something fails

1. Read why, before changing anything:
   - an app: `errorMessage` in `fastero_get_streamlit_app`, then `fastero_get_streamlit_app_logs`, whose start-up
     output ends with the error when a package could not be added;
   - a script: `status` and `error` in `fastero_list_python_runs`, then `fastero_get_python_run_log`;
   - a notebook: `fastero_get_notebook_run`, then the cell outputs in `fastero_read_notebook`.
2. The usual causes:
   - a package that could not be added, or a module that is not there (`ModuleNotFoundError`): fix `requirements.txt`.
     An app applies it on its next start, which `fastero_run_streamlit_app` makes; a script on its next run;
   - a password that is not set (`KeyError` on `os.environ` or `st.secrets`): `fastero_list_secrets` lists the names
     that are. Set the missing one as the move-to-fastero skill's Passwords section says;
   - a limit: a workspace without a paid plan has a day's compute and a few runs at once, and the answer says which.
     Tell the person; do not start it again and again.
3. Fix the files with `fastero_write_streamlit_file`, `fastero_write_python_file` or `fastero_write_notebook`, start
   it again, and read it as in step 1.
4. An app's program runs when someone opens it. Its first start runs the program once: wait about 70 seconds after
   `running`, and any traceback is in the log. A later start does not, so after a fix say the server started and ask
   the person to open the app; whatever the program raises then is in the log.

Never delete an app, a project or a file to start clean without the person's yes.
