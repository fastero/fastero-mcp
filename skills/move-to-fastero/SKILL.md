---
name: move-to-fastero
description: Moves a Streamlit, Gradio, Dash, Flask or FastAPI app, a scheduled Python script or a Colab notebook to Fastero, one piece at a time, checking each works before the next; the person adds its passwords to Fastero's Secrets, so Claude never reads them. Use when someone wants to move, migrate, port or re-host an app from Streamlit Community Cloud or Hugging Face Spaces, a script run by cron or GitHub Actions, or a Google Colab notebook, to Fastero. Works through the Fastero connector.
---

# Move an app, a script or a notebook to Fastero

The rules hold for every source. The sections after them map each source to Fastero's tools.

## Rules

1. **Look before planning.** Read the project itself, not only what the person says: the entry file, the list of
   packages it needs, any Python version it pins, the system packages a Space lists, the workflow that schedules a
   script, and the `sdk` and `app_file` a Hugging Face Space sets for itself. Find the names of the passwords it uses
   in the code (`st.secrets`, `os.environ`, a workflow's secrets). Never open the file that holds their values.
2. **The old place is left alone.** Nothing there is stopped, changed or deleted. It stays up until the person
   says otherwise.
3. **A plan first.** Before creating anything, say what will be made and in which project (`fastero_list_projects`),
   which passwords it needs, and what Fastero does not do for it (the gaps below). Apps, notebooks and scripts use
   compute while they run; Fastero's pricing page has the prices. Always-on apps and bigger machines need a paid
   plan. Wait for the person's yes.
4. **One piece at a time, the smallest first, each checked before the next:**
   - an app: `fastero_get_streamlit_app` shows `running`. On its first start, wait about 70 seconds, then read
     `fastero_get_streamlit_app_logs`: Fastero runs the program once then and writes any traceback there;
   - a script: its run `succeeded` in `fastero_list_python_runs`, and `fastero_get_python_run_log` shows the
     expected output;
   - a notebook: `fastero_run_notebook`, then `fastero_get_notebook_run`, and `fastero_read_notebook` shows no
     error in its outputs.
5. **Say what is not done.** End with what moved and works, what was left out and why, and the address people
   open.

## Passwords

Passwords and API keys become Fastero Secrets, which scripts, notebooks and apps read as environment variables,
and an app also through `st.secrets`. Claude never reads the values.

1. List the names the code reads, from the code itself.
2. Ask the person to add each one in Fastero (**Settings**, **Secrets**, **Add Secret**), under the
   name the code reads, for the whole organisation or for the project. Adding a Secret takes an organisation
   Owner or Admin.
3. `fastero_list_secrets` confirms the names are there.

Each value in a section of a Streamlit app's secrets becomes one Secret, named by its sections and its key joined
by dots: `connections`, then `db`, then `password`. The app reads them back as the same sections; every value comes
back as text. If the person would rather paste a value into this conversation, set it with `fastero_create_secret`,
saying first that it then stays in the chat history. An app never gets a secrets file of its own: Fastero writes one
from the Secrets at each start, and a file of the app's own would replace it.

## Streamlit Community Cloud or a Hugging Face Space → an app

- `fastero_create_streamlit_app` with the files. The platform runs the top-level `app.py`: when the entry file is
  another (`streamlit_app.py`, a Space's `app_file`), add an `app.py` of two lines that runs it, as Fastero's own
  Git import does: import `runpy`, then call its `run_path` with that file's name and `run_name="__main__"`.
- A Space with `sdk: gradio`, or an app that imports dash, flask or fastapi, runs as that kind of app at the same
  address.
- `fastero_run_streamlit_app` starts it; check it as in rule 4. Give the person `viewerUrl`: signed-in members of
  the project open it there. Apps have no public link.
- To keep the app following its code in Git instead, the person imports it in Fastero: **New Streamlit app**, then
  **Git Repo**. Private code can only be linked there.
- Not done: the system packages a Space lists, a Docker or static Space, a GPU, and a Python version
  pin: an app made this way runs Python 3.12, and one made in the Fastero app can pick 3.12 to 3.15.

## A script run by cron or GitHub Actions → a Python project

- `fastero_create_python_project`, then `fastero_write_python_file` for each file, `requirements.txt` included,
  whose packages are added before each run. `fastero_ensure_python_entrypoint` makes the script runnable.
- Run it once with `fastero_run_python_project` and check it as in rule 4 before any schedule.
- `fastero_set_python_schedule` takes the same cron expression, read in UTC unless `timezone` names another. A GitHub
  Actions schedule is in UTC, so it carries over as it is; a server's own timetable may be in local time, so give its
  timezone.
- Jobs that wait for each other become scripts that do: `startAfter` names the one to wait for, in place of a time.
  `retries` tries a failed run again.
- A workflow's secrets become Secrets of the same names. GitHub never shows their values, so the person adds each
  one from wherever they keep it, as under Passwords.
- Not done: a GPU, and steps other than running Python (a deploy, a commit back to GitHub).

## A Colab notebook → a notebook

- `fastero_create_notebook`, then `fastero_write_notebook` with the `.ipynb`'s cells. Cells that add packages
  run as they do in Colab.
- Colab's own `google` module is not there. A file read from Google Drive: `fastero_upload_file` it (up to about
  7 MB) and open it at the `pathInNotebook` it returns. A password read with Colab's `userdata`: a Secret, read by
  its name from `os.environ`.
- `fastero_schedule_notebook` runs it on a timetable, at most every 15 minutes.
- A GPU runtime: notebooks can run on a GPU machine, paid by the second with no plan needed (`fastero_set_notebook_machine`), shared by
  every notebook of the organisation.
