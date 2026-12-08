# experiment-lab

Experiments' runs, and the decisions, findings, protocol rules and open questions about them, for
several projects in one SQLite database, `lab.db`. A project's experiments form a tree: each one
below the experiment that led to it, with the project at the top. `q` answers questions about runs
and records with one DuckDB SQL query; `rec` adds and changes projects, experiments and records;
logging scripts write runs with the module `experiment_lab.lab`; pages at `/lab` show the records
with their evidence and a search of them, the experiment tree with a search of its experiments, runs
and records, the experiments and their runs, the SQL views as tables, a read-only query box, the
files under the projects' folders, every project with a button that deletes one (Projects), and the
version, repository and author of experiment-lab (About, from `pyproject.toml`). The Records,
Experiments, Views and query, and Files pages show the project picked at the top of them; the pages
they link to show the same whatever is picked, and show their project's name in the picker's place
(the Projects and About pages leave it empty). On every page that shows a project, the links to the
four pages open that project. A view's page shows the
view of the project whose query page linked it, its rows sorted by every column from the first, which
replaces an `ORDER BY` of the view; an experiment's page shows its runs latest first. A link to
the query box from the page of an experiment, a run or a record opens it on that item's project. It is meant
for a coding agent and a person working on the same experiments: the agent reads and writes with
`q` and `rec`, the person reads the pages.

## Installation

Installing sets up a lab on this computer: one database for every project's experiments, runs and
records, the commands that write and read it, and the pages that show it. Labs on different
computers share nothing. There are two parts, and Claude Code needs both:

- The package gives three commands. `rec` writes projects, experiments and records; `q` answers
  questions about them with an SQL query; `lab-server` serves the pages at
  http://127.0.0.1:5000/lab. Claude Code runs `rec` and `q`; you read the pages.
- The Claude Code plugin gives two skills. `experiment-lab:experiment-db` holds the instructions
  that tell Claude Code when and how to run `rec` and `q`; without it, Claude Code does not know
  about them. `/experiment-lab:feedback`, which only you run, has Claude Code report how the lab
  served a session (see [Reporting how the lab served a session](#reporting-how-the-lab-served-a-session)).
  The plugin does not install the commands.

Requirements:

- Linux with `curl`, `setsid`, `ionice` and `ss`, which `bin/start.sh` and `bin/restart.sh` use.
- git, [uv](https://docs.astral.sh/uv/getting-started/installation/) and Claude Code.
- Network access during the install, and the first time `q` or the pages read the database, when
  DuckDB downloads its SQLite extension into `~/.duckdb/extensions/`.

Each step says where to type its commands: in a terminal, or in the prompt of a Claude Code
session. A terminal command also runs from Claude Code's prompt with `!` before it.

1. Install the commands. In a terminal:

   ```sh
   git clone https://github.com/dgutson/experiment-lab ~/experiment-lab
   uv tool install --editable ~/experiment-lab
   ```

   Clone to `~/experiment-lab` and nowhere else: the skill tells Claude Code that the code is
   there. uv puts the commands in `~/.local/bin`. If uv warns that this folder is not on your PATH,
   run `uv tool update-shell` and open a new terminal. `rec --help` then prints rec's usage.

2. Start the server. In a terminal:

   ```sh
   ~/experiment-lab/bin/start.sh
   ```

   It prints `running at http://127.0.0.1:5000/lab`; open that address to see the pages, starting
   with Projects. The server runs in the background until the computer restarts; after a restart,
   run `start.sh` again. Only the pages need it: `rec`, `q` and logging scripts work without it.
   The lab's data, the database `lab.db` and the runs' files, is in `~/lab-data` (see
   [The data folder and a project's settings](#the-data-folder-and-a-projects-settings)).

3. Install the plugin. The first command adds this repository as a marketplace, Claude Code's name
   for a source of plugins. The second installs the plugin from it. Run them either in a terminal:

   ```sh
   claude plugin marketplace add dgutson/experiment-lab
   claude plugin install experiment-lab@experiment-lab-marketplace
   ```

   or in the prompt of a Claude Code session, one line at a time:

   ```text
   /plugin marketplace add dgutson/experiment-lab
   /plugin install experiment-lab@experiment-lab-marketplace
   ```

   The terminal commands install it for your user, so it works in every folder; if `/plugin install`
   asks for a scope, choose user. Claude Code sessions started afterwards have the skill; a session
   already running gets it after `/reload-plugins`. In a terminal, `claude plugin list` shows
   `experiment-lab@experiment-lab-marketplace` with `Status: ✔ enabled`.

4. Make a project, or let Claude Code make it. A project groups the experiments, runs and records
   of one piece of work. Its folder is normally that work's git repository. `rec` and `q` work in
   the project whose folder contains the current folder, so Claude Code, started in the repository
   or any folder inside it, works in that project without any setting (see
   [Projects and the experiment tree](#projects-and-the-experiment-tree)).

   You can skip this step. Then, the first time Claude Code records something in a folder outside
   every project's folder, `rec` refuses and suggests `rec project NAME`, where NAME is the name of
   the repository's folder, or of the current folder outside git. Claude Code then makes the
   project, with that name or one it picks, and a one-line description it writes.

   Make the project yourself to choose its name, since a project cannot be renamed. In a terminal,
   in the repository:

   ```sh
   cd ~/src/my-project
   rec project my-project --text "What the project is, in one line."
   ```

   It prints `project my-project, folder ~/src/my-project, files ~/src/my-project, views none`.
   Inside a git repository, the project's folder is the repository's top folder, from whatever
   folder inside it you run the command; with `git worktree`, it is the main worktree's. Outside
   git, or when the repository's top folder holds another project's folder, it is the current
   folder. To change the description, run the same command with the new
   `--text` and `--replace`.

Then work in Claude Code in that folder as usual. It uses the skill when a task is about
experiments, their runs and numbers, or the decisions, findings, protocol rules and open questions
about them; you can also ask it to record a decision or a finding. What it records shows at
http://127.0.0.1:5000/lab; the picker at the top of a page chooses the project.

### Updating

In a terminal, in this order:

1. Get the new code:

   ```sh
   git -C ~/experiment-lab pull
   ```

   `q` and `rec` run it at once: uv installed the clone itself, not a copy (`--editable`). If
   `pyproject.toml` is among the files git lists, reinstall:

   ```sh
   uv tool install --editable ~/experiment-lab --reinstall
   ```

2. Update the plugin. The first command fetches the marketplace's list of plugins, the second
   installs the new version:

   ```sh
   claude plugin marketplace update experiment-lab-marketplace
   claude plugin update experiment-lab@experiment-lab-marketplace
   ```

3. Restart the server, which still runs the old code:

   ```sh
   ~/experiment-lab/bin/restart.sh
   ```

   It stops the server on port `$EXPERIMENT_LAB_PORT` (default 5000), waits for it to end, and
   runs `start.sh`, which prints `running at …`.

4. In each Claude Code session that is running, type `/reload-plugins`. A session that has already
   used the lab keeps the old skill's text, so tell it:

   ```
   experiment-lab was updated. Invoke the experiment-db skill again and follow its new text
   instead of the version you read earlier in this session.
   ```

Some updates change the tables of `lab.db`. The first program of the new code to open `lab.db`
upgrades it: rec, q, a logging script, or the server when it starts. `lab.db`'s version is the
experiment-lab version whose tables it has, 0.0.0 for a `lab.db` that has none. The program copies
`lab.db` to `lab.db.v<version>` in the data folder (`lab.db.v0.0.0`), then runs the upgrade of each
experiment-lab version above it in turn, printing `upgrading lab.db to version …` for each, and at
the end prints where the copy is. All the upgrades are one transaction: if one fails, `lab.db`
keeps the version it had. Delete the copy once the new version works. The version is in SQLite's
`PRAGMA user_version`, as major × 1,000,000 + minor × 1,000 + patch. A `lab.db` of a newer version
than the code knows is refused until experiment-lab is updated.

## Projects and the experiment tree

A project is an experiment with no parent. `rec project NAME --text "what the project is"`, run
once in the project's folder, makes it; its folder is the main worktree of the current git
repository, else the current folder, but the current folder when the main worktree holds another
project's folder (`--folder` sets another, `--folder .` the current folder). The
project of the current folder is the one whose folder holds it, or holds the folder at the same
place in the main worktree of its git repository, so that every worktree of a repository works in
the same projects; else the one whose folder holds that place in another clone of the repository
(one with the same first commit), when only one project's does. rec, q and `lab.py` work in that project, or in the one
named by `--project P` (`Lab(project="P")` in a script): q's views hold only its rows (`--all` reads
every project's), and rec and `lab.py` refuse another project's experiments, runs and records. A
script works in the project of its working folder, not of the folder the script is in. With no
project, q needs `--project` or `--all`, and rec and `lab.py` write nothing.

`rec experiment NAME --text "what it measures and why"` makes an experiment directly below the
project, or below an earlier experiment with `--in PARENT`; given again, `--in` moves it with its
runs and records and the experiments below it. `--move` lets PARENT, and NAME, be in another project
than the one rec works in, so that an experiment filed in the wrong project moves to PARENT's
(`move=True` of `lab.experiment`); rec then prints how many runs, records and experiments moved.
Records filed in the old project itself stay there, and its view files no longer see the experiment.
`--dead-end` marks an idea that failed, which keeps its runs and records so
the reason can be found (a finding says why); `--no-dead-end` clears the mark. `rec tree` prints
the project's experiments, one indented line each, with `[dead end]` after those marked so
(`rec tree EXPERIMENT`, only those below EXPERIMENT), then the project's protocol rules, its protocol
records not superseded, each with its text. Experiment names are unique across the lab, so
a new experiment or project needs a name no experiment has: `rec experiment` and `rec project`
refuse to give an existing one a description other than its own unless `--replace`
(`replace=True` in Python), and an experiment of another project is refused. A new experiment's name
is at most 32 characters, since every q filter, `--in` and `sql:` item retypes it; the words a search
needs go in its description.

The Experiments page shows the tree with, for each experiment, its records, when its first run
started (with no runs, when it was made), its processing duration (the sum of its runs' durations)
and its clock duration (the time during which at least one of its runs was running, shorter when
runs ran at the same time). Both say "not timed" when no run has a duration, and "running" while a
run has not ended. The project's row covers all its experiments. A run measures its duration only
when it is opened before the work starts, as a `with lab.run(...)` block around the work does, or
`rec run` before work that runs elsewhere (below).

The Projects page lists every project, whatever the picker shows: when it was made, its description,
its folder and the number of experiments below it and of their runs and records. A click on a
column's heading sorts the table by that column. Its Delete button
asks first, in a dialog whose default button is Cancel, then deletes from `lab.db` the project, the
experiments below it and their runs, with their params, tags, metrics and files, and records, and
removes the runs' folders from `files/` in the data folder. The project's folder, files folder and
view files are not touched, nor the copies in `evidence/`, which another project's records may cite, and nothing can bring the project back. lab-server runs the delete in
a child process, since it reads `lab.db` only through DuckDB, and refuses it unless the request
comes from its own page: the `Host` must be `127.0.0.1` or `localhost` and the `Origin` that same
address, since a page of any website can post a form to `127.0.0.1`.

## Records

A record is a row of the table `records`: an id, the experiment it is filed in (the project itself
for a record that no experiment fits, with `rec add --in PROJECT`), the label it is shown under (the experiment's name unless given), a kind (decision, finding, protocol or question),
a title, a text in Markdown, an author, a status (open, closed or superseded), the question it
answers, and its evidence: items `run:<run id>`, `file:<path>`, `sql:<query over the views>` or
`record:<id>`, joined by `; `, the run, record or file existing. A `sql:` item runs as the record's
page runs it and is refused if it fails, and each run it returns in a column `run` is added as a
`run:` item, so that the record keeps the runs it relied on (none from an item that returns more
than 20). The file or folder of a `file:` item is copied into the data folder, as
`evidence/<the first 16 hex digits of the SHA-256 of its content>/<its name>`, and the record cites the
copy, so that it shows later what it cited; one over 100 MB is cited where it is, with a warning. rec
warns about a run id in the text that the evidence does not cite. A
new question is open and any other record closed unless a status is given, and a record that answers
an open question closes it. A record whose change was undone, or that a later result shows wrong, is
set superseded, and the record that says so cites it as `record:<id>`. A prediction, the outcome expected before an experiment's first run, is
written as a question, which the finding that checks it answers, so that it stays open until
checked. `rec add` and `rec set` print the records they changed, then, when
they changed how many of the project's records are open, how many are; `rec open` lists them. With
`--quiet` they print only the id of the record added or changed. The view `records` has one row per record, with its project, the
label as its column `experiment`, and its time to the minute (`time`) and in milliseconds
(`time_ms`, to compare with a run's `start_time`). `--text -` (of `rec add`, `rec experiment` and `rec project`)
reads the text from stdin, without its last line breaks, so a quoted heredoc
(`--text - <<'EOF'`) or a file (`--text - < notes.md`) needs no escaping; so does `FIELD=-` of
`rec set` (`rec set ID text=- <<'EOF'`), for one field per call.

The Records page shows, under a question's title, the records that answer it, or that it was
closed without an answer; a question's page shows each answer's text. A record's page links each item of its evidence to its page or file, and shows the rows of a `sql:`
item. An item of no kind, which rec refuses but `lab.db` may hold, is shown as a `file:` item when it
is a `~/` or absolute path, as a link when it is an `http(s)` URL, and as text otherwise.

## Searching

The view `experiments_runs_records` has one row per experiment, run and record: its kind, id, project, experiment,
title and text. An experiment's text is its description; a run's is its note, then its params and
tags as `key=value` lines; a record's is its text. The search box on the Experiments page lists
those of the picked project whose title or text holds every word searched for, in any letter case;
with "only below" checked, only those of the experiment selected in the tree and the experiments
below it. The search box on the Records page lists the picked project's records whose title or text
holds every word. A search holds at most 200 characters, and a query in the query box at most 5000.
Both pages search with the macro `holds_words(text, words)`, true when text holds every word of
words; an agent searches the same way with q:

```sh
q "SELECT kind, id, experiment, title FROM experiments_runs_records WHERE holds_words(title || ' ' || text, 'sample rate')"
q "SELECT id, kind, status, title FROM records WHERE holds_words(title || ' ' || text, 'sample rate')"
```

So that the search finds them, a new experiment needs a description (what it measures and why) and
a record a text; `rec`, `lab.py` and `records.py` refuse one without. A run's note is optional.

## Architecture

| Path | What it is |
|---|---|
| `experiment_lab/` | the package; its `__init__.py` lists what each module holds |
| `experiment_lab/schema.sql` | the tables of `lab.db` |
| `experiment_lab/read.sql` | the SQLite SQL with which `lab.py` reads runs back |
| `experiment_lab/lab.sql` | the views `experiments`, `runs`, `files`, `records` and `experiments_runs_records`, which q and the pages query, and the macros `local_time`, `holds_words`, `latest_runs` and `transcript` |
| `experiment_lab/lab.py` | logging projects, experiments and runs from Python, and reading runs back, with the standard library only |
| `bin/start.sh` | starts the pages' server, `lab-server`, in the background |
| `bin/restart.sh` | stops the `lab-server` on the port, waits for it to end, and runs `start.sh` |
| `checks/check_pages.py` | opens every page of a running server and checks it |
| `checks/check_views.py`, `checks/sqlite_filter_bug.py` | checks to run before changing the DuckDB version |
| `checks/check_commands.py` | runs the commands on a new lab and compares what they print with `checks/check_commands.txt` |
| `checks/check_feedback.py` | runs the feedback module on a transcript it makes and compares what it prints with `checks/check_feedback.txt` |
| `checks/check_upgrades.py`, `checks/schema-0.0.0.sql` | checks that the upgrades of `lab.db` make the tables of `schema.sql` from those of version 0.0.0 |
| `checks/make_scratch.py` | makes a lab with data in it, for the checks and for trying changes |
| `evals/` | the skill's eval cases, and `run.sh`, which runs them |
| `plugin/` | a Claude Code plugin holding the skill `experiment-db`, which tells the agent how to use q, rec and `lab.py`, and the skill `feedback`, which the person runs to send a report on how the lab served a session |

```mermaid
flowchart LR
    subgraph browser["Owner's browser"]
        labpage[["«component»<br/>/lab pages"]]
        mermaid[["«component»<br/>mermaid.js"]]
    end
    shell(["Agent's shell"])
    scripts(["Experiments'<br/>logging scripts"])

    subgraph server["lab-server process (bin/start.sh)"]
        pages[["«component»<br/>pages<br/>FastAPI under uvicorn"]]
        pagesdb[["«component»<br/>an in-memory DuckDB<br/>per project"]]
    end

    subgraph commands["Commands"]
        rec[["«component»<br/>rec"]]
        q[["«component»<br/>q, with its own<br/>in-memory DuckDB"]]
    end
    lab[["«component»<br/>experiment_lab.lab<br/>and .records"]]

    subgraph data["Data folder (~/lab-data)"]
        labdb[("lab.db<br/>SQLite, WAL mode")]
        files[/"files/"/]
    end

    views[/"lab.sql and the project's<br/>view files"/]
    shown[/"the projects' folders<br/>and files folders"/]

    labpage -->|"HTTP /lab"| pages
    labpage --> mermaid
    mermaid -.->|"fetched from /lab/static/"| pages
    shell --> rec
    shell --> q
    rec --> lab
    scripts --> lab
    lab -->|"sqlite3, writes"| labdb
    lab -->|"copies run files"| files
    q -->|"ATTACH, read-only"| labdb
    q -.->|"reads"| views
    pages -->|"a cursor per request"| pagesdb
    pagesdb -->|"ATTACH, read-only"| labdb
    pagesdb -.->|"reads"| views
    pages -.->|"/lab/run/ID/file/"| files
    pages -.->|"/lab/file"| shown
    pages -->|"a child process<br/>deletes a project"| lab
```

There is one database of record, `lab.db`. The DuckDB databases hold no data, only the views over
it.

| Database | Engine | Where | Written by | Read by | Lasts |
|---|---|---|---|---|---|
| `lab.db` | SQLite, WAL mode | data folder | `experiment_lab.lab`, `experiment_lab.records` and `experiment_lab.db_upgrades`, with Python's sqlite3: rec, the logging scripts, the child process that lab-server and q start to make or upgrade `lab.db`, and lab-server's child process that deletes a project | q and the pages, through DuckDB | always |
| the pages' databases, one per project, and one of every project for the pages of an experiment, a run or a record and the Projects page | DuckDB, in memory | the lab-server process | the pages: `lab.db` attached read-only as the catalog `lab`, then the views of `lab.sql` and of the project's view files | the pages, a cursor per request, with file access off | until `lab.sql`, one of the project's view files or its list of them changes |
| q's database | DuckDB, in memory | q's process | q: `lab.db` attached read-only as the catalog `lab`, then the views of `lab.sql` and of the project's view files (with `--all`, lab.sql's alone, over every project) | the SQL given to q | one q call |

Several processes may write at once and no server is needed for it: each write is one short
transaction that starts with `BEGIN IMMEDIATE` and waits up to 60 s for another writer to finish.
In WAL mode readers do not block writers and see only finished transactions.

DuckDB reads `lab.db` through its own copy of SQLite, which it downloads once as its
`sqlite_scanner` extension into `~/.duckdb/extensions/`. Two copies of SQLite in one process do not
see each other's locks (https://www.sqlite.org/howtocorrupt.html, section 2.2.1), so no process
opens `lab.db` with both: the writers use only Python's sqlite3, and q and the pages only DuckDB.
That is why lab-server makes a missing `lab.db` in a child process.

## Reporting how the lab served a session

In a Claude Code session that used the lab, type `/experiment-lab:feedback`. Claude Code writes a
report from that session:
- the frictions, each with its command, the error it printed, what fixed it and the turns it took;
- the tokens spent for little;
- the work it did by hand that the lab could do;
- whether `q` found the old results and `rec` recorded the new ones;
- what the lab lacks.

When the session went well, Claude Code says so in one line and sends nothing. Project names, paths
and values in the report are replaced with neutral ones, unless your words after the command allow
real ones (`/experiment-lab:feedback keep the real names`). Claude Code shows the whole report and
asks you whether to send it. With your yes, it opens a public issue in this repository, labelled `agent-feedback`, with `gh`. Without a
`gh` login, it saves the report in the data folder's `feedback/` folder and gives you the link to
open the issue by hand. A session that does not run the command has nothing more in its context.

`experiment_lab/feedback.py` writes most of the report: it reads the session's transcript, lists
each lab command that failed, ran more than once or printed much, and each search that found nothing
and was run again, and makes the names neutral. In a session that sent a report before, it lists only
what came after the last one. The
agent adds only what it alone knows, such as what the work was and what the lab lacked, so the
report costs it few tokens.

## The skill's evals

`evals/` holds eval cases for the skill, outside `plugin/` so that an installed plugin does not
copy them. In each case, an agent given the plugin, and one without it, does a task in a small lab
of its own (`evals/make_lab.py`), and graders check the commands it ran, what rec printed and what
it answered. `evals/run.sh` runs them with this clone's code through `claude plugin eval`, which
takes the options given (for example `--case dead-end --runs 1 --model sonnet`), and puts the
results in `evals/results/`. `evals/baseline.md` has the last full run's scores and costs.

## Logging and reading runs from Python

`experiment_lab/lab.py` uses only Python's standard library, so a logging or report script imports it from
any Python 3.12 without installing anything: `PYTHONPATH=~/experiment-lab python3 script.py`.

```python
from experiment_lab.lab import Lab

lab = Lab()                                       # $EXPERIMENT_LAB_DATA, else ~/lab-data
lab.project("my-project", "What the project is.")  # once, from the project's folder
lab.experiment("rate test", "What it measures and why.")       # once, as rec experiment; parent="..." to put it below another
with lab.run("rate test", "run 1", params={"rate": 48000}, note="Markdown") as run:
    run.log_metrics({"accuracy": 0.91}, step=3)   # every value is kept, with its step and time
    run.set_tags({"outcome": "pass"})
    run.log_file("plot.png")                      # copied to files/<run id>/plot.png
    run.log_file("out/a.json", name="case-1/a.json")  # to files/<run id>/case-1/a.json
    run.log_json("result.json", {"passed": [1, 3]})   # written to files/<run id>/result.json
    run.log_text("summary.md", "# Rate test")         # the same for text
```

A run ends FINISHED when its `with` block ends, FAILED on an exception and KILLED on Ctrl-C; without
a `with` block, call `run.end()`.

A process stopped by SIGTERM (`kill`, `timeout`, a background task that is stopped) sends SIGTERM to
the processes it started and theirs, which are its runs' work too, ends the runs of its `with` blocks
KILLED, then dies of the signal as it would without the lab. It stops those processes first, since a
SIGKILL may follow soon. A process forked inside a block, which has no runs of its own, dies as
without the handler. The lab sets this
handler only from the main thread and only while SIGTERM has its default action, so a script's own
handler is left alone, and gives the default back when the last block ends. A process killed in a
way it cannot see (SIGKILL, the OOM killer, a restart) leaves its runs RUNNING; every `Lab` opened
on the same host, which includes every rec command, ends KILLED each RUNNING run whose process is
gone, at the time of its last metric, else its start. A run is matched to its process by the host
name, the pid namespace and the pid that its `with` block stored, so a run started inside a
container or a sandbox with its own pid namespace is left to a `Lab` opened there. A run without a
`with` block, such as one of `rec run`, has no process of its own and is ended only by `run.end()`
or `rec end`.

`rec stop RUN ...` stops runs from another shell: it sends SIGTERM to each run's process, when that
process is on this host, in its pid namespace, and has this lab's `lab.db` open (so that a pid that
now names another process is left alone), waits until the runs have ended, at most a minute, and
prints how each did. It sends no SIGKILL. Claude Code's TaskStop sends SIGTERM and about 1.5 seconds
later SIGKILL, so a run of a task it stops ends KILLED only if the handler's write is done by then.

Work that runs outside the Python that logs it, such as a background job, another tool or a person,
is timed by a run opened before it starts and ended by another process. `rec run EXPERIMENT NAME
[--note T] [--start T]` starts the run and prints its id, then, on stderr, how to end it and where an
agent trial's transcript is. When the work ends, `rec end RUN
[--status FINISHED|FAILED|KILLED] [--at T] [--metric K=V ...] [--tag K=V ...] [--file PATH[=NAME] ...]`
logs its metrics (at step 0), tags and files (copied as NAME, the file's own name unless given),
then ends it. It refuses a wrong item before it writes anything, a run that has ended and an end
before the run's start. A result that needs computing, a param or a metric of several steps is
logged by a script through `lab.run_by_id(run_id)`, which refuses an id that is no run of the lab's
project, and the script calls `run.end()`. `run.end(at=...)` and `--at` give an end earlier than
now. A run id given to `lab.run_by_id`, `lab.file`, `lab.json`, `rec end`, `rec stop` or a `run:`
item may be its first 8 characters or more, when they start no other run's id; a record keeps the
whole id.

A time, in rec (`rec add --time`, `rec run --start`, `rec end --at`) and in `lab.py` (`lab.run(start=)`,
`run.log_metrics(at=)`, `run.end(at=)`), is ISO 8601 text, as `"2026-09-10 12:00"` or
`2026-09-10T12:00`, local unless it ends in `Z` or an offset (`2026-09-10T10:00Z`,
`2026-09-10T12:00+02:00`). `lab.py` also takes a `datetime`, or milliseconds since 1970.

The macro `latest_runs(experiment_name, keys)` gives an experiment's latest FINISHED run, by start
time, for each combination of the values of the params named in the list keys, as rows of the view
`runs`:

```sh
q "SELECT name, params, metrics FROM latest_runs('rate test', ['rate'])"
```

A later run changes what it returns, so a record's evidence cites the runs it returned
(`run:<run id>`), not the query.

An agent trial is a run that logs the agent's transcript, as `transcript.jsonl`. The macro
`transcript(path)` gives a Claude Code transcript (a JSONL file, or the files of a glob) as rows, one
per item of a message: file, line, time, role, kind (text, thinking, tool_use, tool_result), tool,
call, input, text, error, message, model, each API call's `context_tokens` (input, cache read
and cache creation) and `output_tokens`, on its first row only, so that `sum()` counts each call
once, and the entry's `uuid`, `meta` and `sidechain` (true for text the person did not type: what
the harness added, such as a skill's text, and a subagent's turns), `user_type`, `entrypoint` and
`cwd`. A session's transcript, under `~/.claude/projects`, has every call's tokens; the output of
`claude -p --output-format stream-json` counts output tokens before each call ends, and the macro
leaves them NULL there:

```sh
q "SELECT sum(output_tokens) FROM transcript(data_folder() || '/files/<run id>/transcript.jsonl')"
```

The path is a constant: DuckDB refuses a column of another table there (`files f, transcript(f.path)`).
A project's trials are every run's transcript, read by a glob and joined with the view `files`, which
holds the current project's runs only:

```sh
q "SELECT f.experiment, f.run, t.input ->> 'command' FROM transcript(data_folder() || '/files/*/transcript.jsonl') t
   JOIN files f ON f.path = t.file WHERE t.tool = 'Bash' AND t.kind = 'tool_use' AND t.error"
```

A report script reads runs back through `lab.py` too, with no DuckDB. `lab.runs(experiment)` gives
the experiment's FINISHED runs, oldest first, each with `id`, `name`, `status`, `start_time`,
`end_time`, `params`, `tags`, `metrics` and `note`: params and tags as text, and each metric's
latest value, as the view `runs` has them. Its keywords, all optional, narrow them: `status=None`
for any status; `params=` and `tags=`, for each key a value or a tuple of the values allowed;
`has_metric=`, a metric the run logged; and `latest_by=`, a param or a list of them, which keeps
the latest run for each combination of their values, as `latest_runs` does. `lab.file(run_id,
name)` is the path of a file the run logged, and `lab.json(run_id, name)` its JSON, parsed. Both
print on stderr the records whose evidence cites the run, each record once per `Lab`, since one of
them may correct what the file holds, which stays as it was logged:

```python
for run in lab.runs("rate test", tags={"outcome": "pass"}, latest_by="rate"):
    print(run.params["rate"], run.metrics["accuracy"], lab.json(run.id, "case-1/a.json"))
```

To record a decision or finding from a script, `experiment_lab.records.add` does what `rec add`
does.

## The data folder and a project's settings

The lab's files are in the data folder, `$EXPERIMENT_LAB_DATA` (default `~/lab-data`): `lab.db`,
the runs' files in `files/`, the copies of the files that records cite in `evidence/`, start.sh's `server.log`, and the copy `lab.db.v<version>` that an upgrade
leaves (Updating). start.sh serves the pages on port
`$EXPERIMENT_LAB_PORT` (default 5000) and exits at once if a server already answers there;
restart.sh restarts the server on that port. There is no stop command: kill the `lab-server`
process, which outlives the shell that started it. `lab.db` and its tables are made by the first
program that writes, and by lab-server when it starts.

A project's settings are in its row of `lab.experiments`, and `rec project NAME` changes those
given:

- `--folder F`: the project's folder, which tells rec, q and `lab.py` which project they are in.
- `--files F`: the folder the Files page opens, by default the project's folder.
- `--views FILE ...`: the project's view files, run after `lab.sql` in this order; `--views` alone
  clears them.

Paths may start with `~`; others are taken relative to the current folder. Each project has its own
DuckDB database in the pages and in q, so two projects may have views of the same name. q reads the
view files each time it runs, the pages whenever one changes. A statement of a view file that fails
is skipped: q prints its error on stderr, and the pages show it on the Records page and above the
list of views.

A view file holds DuckDB `CREATE VIEW` statements over the views of `lab.sql` and the tables of
`lab.db` in the catalog `lab` (`lab.experiments`, `lab.runs`, `lab.params`, `lab.tags`,
`lab.metrics`, `lab.files`, `lab.records`). In a project's database the views of `lab.sql` hold only
that project's rows, whose name `current_project()` returns, and the tables every project's;
`data_folder()` returns the data folder's absolute path, which the view `files` uses for each
logged file's `path`. The tables keep times as milliseconds since 1970, as do the views'
`start_time`, `end_time` and `time_ms`; their `created`, `time`, `started` and `ended` are local
time to the minute, as `2026-08-31 21:03`, which `local_time(ms)` writes. For example:

```sql
-- One row per finished run of "rate test", with its accuracy.
CREATE VIEW accuracy AS SELECT name, metrics['accuracy'] AS accuracy
    FROM runs WHERE experiment = 'rate test' AND status = 'FINISHED';
```

## Diagrams

Record texts, notes, descriptions and `.md` files are shown as Markdown, and their
```` ```mermaid ```` blocks are drawn as diagrams in the browser by mermaid.js 11.17.2. The pages
fetch it from the package itself (`experiment_lab/static/`, with its MIT license), so no diagram text
leaves the computer and the server needs no Node. 11.17.2 is the version mermaid-cli 11.16.0 uses,
so `mmdc -i x.mmd -o x.svg` checks a diagram the way the pages draw it. A diagram that does not
parse shows Mermaid's error above its text.

To change the version, take `package/dist/mermaid.min.js` and `package/LICENSE` from
`npm pack mermaid@VERSION`, store them as `experiment_lab/static/mermaid-VERSION.min.js` and
`mermaid-VERSION.LICENSE`, and change the file name in `experiment_lab/templates/lab/base.html`.

## Files

`/lab/file?path=P` shows the file or folder P, a `~/` or absolute path, when it is under a project's
folder or files folder or the data folder's `evidence/`, and answers 404 for anything else. A folder is shown as a list of its files,
a `.md` file as Markdown (`&raw=1` for its text), an HTML file with scripts off, a text file as plain
text, and any other file as it is. The pages link to `/lab/file` each `file:` item of a record,
each `~/` or absolute path in a Markdown text, also one that is all of a code span, and each table
cell, such as a run's param or tag, that is all such a path, when `/lab/file` serves it; a relative
path is not linked. On a record's page, a folder's page and a
run's page, an audio file has a player next to its link, which fetches nothing until it plays, and
an image is shown next to its link.

## Checking the pages

```sh
uv run --script ~/experiment-lab/checks/check_pages.py [--shots FOLDER] [URL]
```

It opens every page of the server at URL (default `http://127.0.0.1:$EXPERIMENT_LAB_PORT`) and fails
unless each returns 200 and only the four pages of the picked project show the picker. It visits the
pages of every project, picking each with the cookie the project picker sets. It then opens the
pages with diagrams, audio players or images, and the first page of each kind, in the installed
Google Chrome, in the light and the dark scheme, and checks that each diagram is drawn or shows
Mermaid's error, each player loads its audio, each image shows, the page follows the scheme and
fetches nothing from another host. With `--shots`, it saves screenshots of the pages with diagrams.

## Changing the DuckDB version

DuckDB is pinned in `pyproject.toml`, `checks/check_views.py` and `checks/sqlite_filter_bug.py`. Set the
new version in the two scripts first and run both while nothing is logged to the lab:

```sh
cd ~/experiment-lab && uv run --script checks/check_views.py && uv run --script checks/sqlite_filter_bug.py
```

check_views.py must end with "the two reads agree" and sqlite_filter_bug.py must say "fixed". Then
set the version in `pyproject.toml`, run `uv lock`, and reinstall:
`uv tool install --editable ~/experiment-lab --reinstall`.
