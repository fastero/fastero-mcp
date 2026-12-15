---
name: move-to-fastero
description: Moves a Streamlit or Gradio app, a scheduled Python script or a Colab notebook to Fastero, one piece at a time, checking each works before the next, with its passwords moved from the local file straight to Fastero by name, never read. Use when someone wants to move, migrate, port or re-host an app from Streamlit Community Cloud or Hugging Face Spaces, a script run by cron or GitHub Actions, or a Google Colab notebook, to Fastero. Works through the Fastero connector.
---

# Move an app, a script or a notebook to Fastero

The rules hold for every source. The sections after them map each source to Fastero's tools.

## Rules

1. **Look before planning.** Read the project itself, not only what the person says: the entry file,
   `requirements.txt`, `runtime.txt` or `.python-version`, `packages.txt`, workflow files, and the README's front
   matter on a Hugging Face Space (`sdk`, `app_file`). Read the code for the passwords it uses (`st.secrets[...]`,
   `os.environ[...]`, `${{ secrets.NAME }}`). Never open `.streamlit/secrets.toml` or `.env` to read them: their
   names come from the command under Passwords, which prints names only.
2. **The old place is left alone.** Nothing there is stopped, changed or deleted. It stays up until the person
   says otherwise.
3. **A plan first.** Before creating anything, say what will be made and in which project (`fastero_list_projects`),
   which passwords it needs, and what Fastero does not do for it (the gaps below). Apps, notebooks and scripts use
   compute while they run; fastero.com/pricing has the prices. Always-on apps and bigger machines need a paid plan.
   Wait for the person's yes.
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
and an app also through `st.secrets`. Claude sets them without reading them: the values go from the person's file
straight to Fastero. Setting a Secret takes an organisation Owner or Admin.

Write this file to a temporary folder (needs Python 3.11 or later):

```python
# set_secrets.py: send a secrets.toml's or .env's values to Fastero as Secrets, printing names only.
#   python set_secrets.py --names <file>                 list the names
#   python set_secrets.py <file> [projectId]             set them (needs FASTERO_KEY)
import json, os, sys, time, tomllib, urllib.request

def entries(path):
    if path.endswith(".toml"):
        def flat(table, prefix=""):
            for key, value in table.items():
                if isinstance(value, dict):
                    yield from flat(value, f"{prefix}{key}.")
                else:
                    yield f"{prefix}{key}", value if isinstance(value, str) else json.dumps(value)
        with open(path, "rb") as f:
            yield from flat(tomllib.load(f))
        return
    for line in open(path, encoding="utf-8"):
        line = line.strip().removeprefix("export ").strip()
        if line and not line.startswith("#") and "=" in line:
            name, value = (part.strip() for part in line.split("=", 1))
            yield name, value[1:-1] if len(value) > 1 and value[0] == value[-1] and value[0] in "'\"" else value

if sys.argv[1] == "--names":
    for name, _ in entries(sys.argv[2]):
        print(name)
    sys.exit()
path, project = sys.argv[1], (sys.argv[2] if len(sys.argv) > 2 else None)
for name, value in entries(path):
    arguments = {"name": name, "value": value, **({"projectId": project} if project else {})}
    request = urllib.request.Request(
        "https://api.fastero.com/api/v1/mcp",
        json.dumps({"jsonrpc": "2.0", "id": 1, "method": "tools/call",
                    "params": {"name": "fastero_create_secret", "arguments": arguments}}).encode(),
        {"Authorization": f"Bearer {os.environ['FASTERO_KEY']}", "Content-Type": "application/json"},
    )
    reply = json.load(urllib.request.urlopen(request, timeout=60))
    result = reply.get("result") or {}
    failed = reply.get("error", {}).get("message") or (result.get("isError") and result["content"][0]["text"])
    print(f"{name}: {failed or 'set'}")
    time.sleep(0.5)
```

1. Run `python set_secrets.py --names <file>` yourself for the names.
2. Ask the person to create a key in Fastero (**Settings → AI Agent Access → Create key**) with **List, create and
   replace Secrets** ticked, and to run, in their own terminal, `FASTERO_KEY=<key> python set_secrets.py <file>
   <projectId>` (in PowerShell: `$env:FASTERO_KEY='<key>'` first). The key and the values stay out of this
   conversation. A name already set is refused and left as it is: `fastero_update_secret` replaces one.
3. `fastero_list_secrets` confirms the names are there.

A section of a `secrets.toml` becomes dotted names (`connections.db.password`), and the app reads them back as the
same sections; numbers and true or false come back as text. If the person would rather paste a value into this
conversation, set it with `fastero_create_secret`, saying first that it then stays in the chat history. An app never
gets its own `.streamlit/secrets.toml`: Fastero writes one from the Secrets at each start, and a file of the app's
own would replace it.

## Streamlit Community Cloud or a Hugging Face Space → an app

- `fastero_create_streamlit_app` with the files. The platform runs the top-level `app.py`: when the entry file is
  another (`streamlit_app.py`, a Space's `app_file`), add an `app.py` of two lines that runs it, as Fastero's own
  Git import does: `import runpy` and `runpy.run_path("streamlit_app.py", run_name="__main__")`.
- A Space with `sdk: gradio`, or an app that imports dash, runs as a Gradio or Dash app at the same address.
- `fastero_run_streamlit_app` starts it; check it as in rule 4. Give the person `viewerUrl`: signed-in members of
  the project open it there. Apps have no public link.
- To keep the app following its repository instead, the person imports it from Git in Fastero
  (fastero.com/docs/deploy-streamlit-from-git); a private repository can only be linked there.
- Not done: `packages.txt` (system packages are not installed), a Docker or static Space, a GPU, and a Python version
  pin: an app made this way runs Python 3.12, and one made in the Fastero app can pick 3.12 to 3.15.

## A script run by cron or GitHub Actions → a Python project

- `fastero_create_python_project`, then `fastero_write_python_file` for each file, `requirements.txt` included,
  which is installed before each run. `fastero_ensure_python_entrypoint` makes the script runnable.
- Run it once with `fastero_run_python_project` and check it as in rule 4 before any schedule.
- `fastero_set_python_schedule` takes the same cron expression, in UTC: a GitHub Actions `schedule:` is UTC too, so
  it carries over as it is; a server's crontab may be in local time.
- A workflow's `env:` values from `${{ secrets.NAME }}` become Secrets of the same names. GitHub never shows them, so
  the person puts them in a local `.env` for the command under Passwords.
- Not done: a GPU, and steps other than running Python (a deploy, a commit back to the repository).

## A Colab notebook → a notebook

- `fastero_create_notebook`, then `fastero_write_notebook` with the `.ipynb`'s cells. `!pip install` and `%pip`
  lines run as they do in Colab.
- `google.colab` is not there. A file read from Google Drive: `fastero_upload_file` it (up to about 7 MB) and open
  it at the `pathInNotebook` it returns. `userdata.get("NAME")`: a Secret, read as `os.environ["NAME"]`.
- `fastero_schedule_notebook` runs it on a timetable, at most once an hour.
- A GPU runtime: notebooks can run on a GPU machine with a paid plan (`fastero_set_notebook_machine`), shared by
  every notebook of the organisation.
