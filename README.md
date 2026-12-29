# Fastero MCP server

Query your databases and build dashboards, Python apps and reports your team logs in to, from
Claude, GitHub Copilot, Cursor or another MCP client.

Fastero is a hosted service. Its MCP server runs at `https://api.fastero.com/api/v1/mcp`, and it is
listed in the official MCP Registry as `com.fastero/fastero` and in
[Claude's connector directory](https://claude.ai/directory/connectors/fastero).

## What you can do

Ask in plain words. Your assistant works inside your Fastero workspace, and what it builds stays
there for your team:

- **Explore your data.** List your connections and tables, run read-only SQL, and read the
  definitions your team agreed on, such as what counts as revenue.
- **Build dashboards.** Save queries and turn them into charts, tables and number cards on a
  dashboard your colleagues open with their own login.
- **Share and schedule.** Invite teammates, publish a public read-only link to a dashboard, or email
  a dashboard, with a PDF attached, to people in your workspace every Monday.
- **Ship apps and code.** Deploy a Streamlit, Gradio, Dash, Flask or FastAPI app behind your Fastero login, and
  run notebooks and Python scripts now, on a schedule, or each time another one finishes, with your secrets injected.
- **Watch the numbers.** Get an email when a number crosses a line.

## What the tools can send, publish, delete, pay for and change access to

Most of the server's tools read, or make new things inside your workspace. The ones below go further.
All of them are marked in the server as not read-only, and every one that deletes or replaces something
is also marked destructive, so your MCP client can ask you first.

- **Send.** Email a dashboard, with a PDF of it, on a timetable (`fastero_schedule_dashboard_email`);
  email when a number crosses a line or looks unusual, or a result changes (`fastero_create_alert`); email what it
  found about an alert that fired (`fastero_answer_alert`); email a scheduled notebook's results
  (`fastero_schedule_notebook`); send the pictures a scheduled script saves by email, or to a Slack channel Fastero
  was invited to (`fastero_set_python_schedule`). Every one of these emails goes only to members of your workspace.
  A job can also call
  a destination an admin of your workspace registered when it fails, finishes or its alert fires
  (`fastero_set_job_callback`).
- **Publish.** Ask for a public link to a dashboard, which anyone with the link can open without signing
  in (`fastero_share_dashboard`); a new link goes live only once an Owner, Admin or Editor confirms it in
  Fastero. Publish a widget's rows at a web address that anyone holding its key can read
  (`fastero_publish_widget_api`); the workspace's owners are emailed about every one. Nothing else the
  tools make is public: dashboards, pages and apps open with a Fastero login.
- **Delete or replace.** Delete dashboards, charts, queries, pages, notebooks, files, Python projects,
  Streamlit apps and database connections, for everyone in the workspace and for good
  (`fastero_delete_dashboard`, `fastero_delete_report`, `fastero_delete_query`, `fastero_delete_page`,
  `fastero_delete_notebook`, `fastero_delete_file`, `fastero_delete_python_project`,
  `fastero_delete_streamlit_app`, `fastero_delete_connection`). A delete waits until the person
  the agent works for confirms it in Fastero, unless their agent made the thing within the last day.
  Deleting a connection never touches the database itself.
  Editing replaces what was there: a dashboard, query, chart, page or definition
  (`fastero_update_dashboard`, `fastero_update_query`, `fastero_update_report`, `fastero_update_page`,
  `fastero_save_definition`), a notebook's cells (`fastero_write_notebook`), an app's or Python
  project's files (`fastero_write_streamlit_file`, `fastero_replace_streamlit_files`,
  `fastero_write_python_file`), a file uploaded under the same name (`fastero_upload_file`), a file's
  name (`fastero_rename_file`), a Secret's value (`fastero_update_secret`). Restarting an app ends
  the sessions of anyone using it (`fastero_run_streamlit_app`).
- **Pay.** Running notebooks, Python projects and Streamlit apps, now or on a timetable
  (`fastero_run_notebook`, `fastero_schedule_notebook`, `fastero_run_python_project`,
  `fastero_set_python_schedule`, `fastero_run_streamlit_app`), uses compute, and that code does what it is
  written to do, with your Secrets. Without a paid plan, compute is free up to a daily limit. If someone
  in your workspace chose a bigger machine for a project, app or notebook server in the Fastero app, its
  time is charged to the workspace's prepaid balance, which can top itself up from the card on file.
  Keeping an app always on (`fastero_set_streamlit_always_on`) needs a paid plan and keeps it using
  compute while nobody uses it. No tool buys a plan, adds a card or moves money.
- **Change access.** Invite someone by email to one project as a viewer who can open it and the
  connections behind it, sent only once an Owner or Admin confirms it in Fastero
  (`fastero_invite_to_project`), or cancel the invitation (`fastero_cancel_project_invite`). Turn off a
  public link or a widget's address (`fastero_revoke_dashboard_share`, `fastero_unpublish_widget_api`).
  Add a database connection the whole workspace can query (`fastero_create_connection`), and make the
  SSH key that lets Fastero through a bastion to it (`fastero_create_ssh_key`) or the key it signs in
  to Snowflake with (`fastero_create_snowflake_key`). Create or replace
  Secrets, which code run in Fastero receives (`fastero_create_secret`, `fastero_update_secret`). Switch
  schedules, triggers and automatic refreshes on or off (`fastero_set_schedule_enabled`,
  `fastero_enable_trigger`, `fastero_disable_trigger`, `fastero_set_dashboard_refresh`,
  `fastero_set_page_refresh`).

When you sign in, or make a key in Fastero for a client that cannot sign in, you choose which of these
it may use.

## Connect

You need a Fastero account: [sign up](https://app.fastero.com/signup?utm_source=github&utm_medium=listing&utm_campaign=aud2-agents).

How to connect Claude, Claude Code, Cursor, VS Code, Gemini CLI, Replit and other clients, with a sign-in or a
key, is on [fastero.com/product/mcp-server](https://fastero.com/product/mcp-server?utm_source=github&utm_medium=listing&utm_campaign=aud2-agents).
When a client signs in to Fastero, you pick a workspace and approve what the assistant may do.

## This plugin

The plugin is three skills and the server's address:

- **dashboards** tells Claude how to build a dashboard in Fastero that your team opens with their own login:
  finding your data, using your team's definitions, saving charts, sharing and emailing the dashboard, and
  alerts.
- **apps** tells Claude how to host a Python web app behind your team's login and run notebooks and Python
  scripts on a schedule, and how to find out why one failed and fix it.
- **move-to-fastero** tells Claude how to move an app from Streamlit Community Cloud or Hugging Face Spaces, a
  script that runs on a timetable elsewhere, or a Colab notebook to Fastero, one piece at a time. It leaves the
  old place as it is, and has you add the passwords to Fastero's Secrets yourself, so their values never pass
  through the conversation.

The skills are text, and nothing in the plugin runs on your computer. The only place it connects to is
Fastero's MCP server, which you sign in to. Fastero's public project on GitHub also works as a Cursor plugin and a
Gemini CLI extension.

## Security

- You sign in and approve what the assistant may do. It acts as you, in the one workspace you chose,
  and never beyond what your own account may do there.
- Connection passwords, Git tokens and Secret values are never returned by any tool. Code you run in
  Fastero receives your Secrets, and a Streamlit app linked to a connection receives that
  connection's login, so anything that code prints is visible to the assistant.
- Fastero lists each workspace's sign-ins and keys under **Settings → Developers**, and revoking one
  ends it at once.

## Example requests

- "Show me the tables in my sales database."
- "Build a dashboard called Sales overview: revenue and orders for the last month, revenue by month
  for the last two years, and the ten products with the most revenue."
- "Email this dashboard to me every Monday at 8am London time."
- "Deploy the Streamlit app in this folder to Fastero and give me the link."
- "Alert me when daily signups drop below 20."

## Help

Questions and feedback: [fastero.com/contact](https://fastero.com/contact).
