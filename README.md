# Docket

A docket for your work day: one task list that your own [Claude Code](https://claude.com/claude-code)
keeps current from Slack, email, calendar, GitHub, Linear and Notion, and a page on your computer to
work through it. One task in **Now**, the rest queued below, your day on the side.

It runs on your computer, with your Claude Code and whatever it's connected to. There's no server and
no account, and nothing to install beyond Python. The task list is a JSON file in a folder only you can read.

## What it does

- **A list that carries over.** Every 15 minutes from 08:00 to 20:00 Claude reads only what's new since the
  last run and updates the list. It adds what you owe (promises, unanswered questions, review requests,
  decisions, deadlines), updates open tasks and adds today's meetings. Every task links to its source:
  the Slack thread, the PR, the doc.
- **Rules that keep it honest.**
  - A field you set stays yours, and the refresh leaves it alone.
  - A task is done only with evidence: a draft isn't sent, silence isn't done.
  - A review asked of you is done once `gh` shows you approved the PR, within a few minutes,
    without waiting for the next refresh.
  - A task about one PR (a review, a task whose links all go to that PR, or your agent's task for its PR)
    is done once the PR is merged or closed, checked with `gh` every few minutes, even while your agent
    is off. Open it again and it stays open.
  - Each refresh also rechecks the open tasks' own links: a Slack question that was answered (by you or
    someone else), a closed issue, a merged PR, each closes its task with the link as evidence.
  - A task you dropped or finished doesn't come back. Dropping one about an Immunefi report drops the report: a later
    email about it (a new message, a verdict) isn't a new task, for 60 days.
  - An overdue task rolls to today and shows how often it slipped.
- **Reply to Claude** on a task (`c`): "ask Sam for a review in the team thread". It finds the thread,
  links it, rewrites the next step and answers under your note, usually in about a minute. If the note
  says to send something ("text Sam that it's merged", "comment on the PR that CI is fixed"), Claude
  drafts it: the task shows where it goes and the text, in a box you can edit. **Send** sends it as
  you, as it stands in the box, and the task waits on whoever it went to; **Discard** drops it. The
  refresh reads your notes too.
- **Today** on the side is your day as a grid: meetings where they fall, with a **Join** link for calls,
  and your open work fitted into the free time from now to the end of your `hours`. Work comes first,
  in your order, each for as long as it takes (90 minutes until you say), carried on into the next gap
  when it doesn't fit, and quick tasks are batched in the short gaps. Click a block to open its task;
  dragging one onto another moves that task in your order too ("Clear your order" moves all of it to
  To sort, after confirmation). The plan is
  worked out again as the day goes.
- **Now:** **Done**, **Snooze** (15 or 30 minutes, an hour or two, tomorrow, Monday, next week, a date;
  in Work it's **Remind me**, and a row's **15m** / **30m** / **1h** / **2h** / **4h** / **1d** put it off from the list: it stays greyed
  in its place, with the time, until then),
  **Waiting** (on someone else; on a waiting task it's **Not waiting**, back to open), **Drop**, **Open** the source, **→ Work** / **→ Triage** (`m`: real
  work or not; the refresh leaves your choice alone). **→ Work** shows your Work order: click the task
  it goes above, or **At the end**, **Undo**.
- **Two tabs** (`1`, `2`).
  - **Triage** is the back-and-forth, and where everything new lands, P0 first: Now on top, then **Up
    next**. New work (a Linear issue or review just asked of you, deep work the refresh found, a new
    task of your agent's) is marked **deep work · → Work**: **→ Work** puts it in its place in your
    order. It stays in Up next, greyed, while it waits, until you place it. **Waiting**, **Later** and
    **Handled today** fold the rest below. Add your own tasks here.
  - **Work** is your real work as one list in the order you'll do it, only what you put there: one
    row per piece of work, with whoever is on it. A Linear issue or review, deep work that isn't on
    Linear yet ([below](#work-linear)), and everything your agent does: its task for an issue shows on
    the issue's row, first, as **agent working** / **agent: your move** / **agent waiting**. A row your
    agent is on (its own, or the issue's) is greyed and never **next** while the agent works or waits,
    and active again when it's your move (say go, sign, answer). The Claude sessions working on it show on the row too. Drag a
    row by its grip to reorder (the page scrolls while you hold it near an edge), or `Shift+J` /
    `Shift+K`. Rows waiting on someone, or snoozed or planned for a later day, stay in their place, greyed (there's no Waiting or Later fold here),
    and the first one you can act on is marked **next**. A row says its Linear issue and its status there
    (In Progress, In Review…), or links to create one, what your agent is doing on it (working, for how long; your move;
    waiting on whom) and the Claude sessions on it. Click a row (or `space`) to open it in place: the
    next step, the links, the note to Claude, the buttons, and **Takes** (15 minutes to 4 hours) for
    the day's plan.
- **On the side:**
  - Today's meetings, with a now line and free gaps.
  - Your **pull requests** (read with `gh`), in two tabs. **Mine** groups them as ready to merge, needs
    you (conflicts, CI failing, changes requested), waiting, and drafts. **Reviewing** groups the PRs
    you're asked to review or have reviewed: review requested, new commits since your review,
    **reviewed, not approved** (you only commented and every thread you're in is resolved: likely the
    approve you forgot), waiting on the author, approved.
  - **A shared order** for the team's PRs, if you name one ([below](#shared-order)): a PR in it says its
    place and status (**#3 · Code review**), Reviewing lists the queued ones first, in that order, and
    **↑ ↓** move one in it for the whole team.
  - Click a card's title to fold it to just the title, and again to open it; Docket remembers which
    are folded.
  - **Your agent**, always: whether it's on, off, paused or offline, what to sign, and every task it
    has open (and done today) by who has the move, with what it's doing, its PR and links; a task
    that's also a row says **on your list**.
  - **Sessions not on your list**, only when a Claude session no task claims (**Make it a task** brings
    it to Triage, claiming it).
- Keys: `j`/`k` move · `d` done · `s` snooze · `w` waiting · `x` drop · `o` open · `c` reply ·
  `u` undo · `n` new task · `r` refresh.

## Setup

You need Python 3.9 or newer, [Claude Code](https://claude.com/claude-code) signed in and connected to
your tools (Slack, calendar, etc.), and optionally the [GitHub CLI](https://cli.github.com) (`gh`) for
the PR panel.

```bash
pip install git+https://github.com/kelemeno/docket.git
docket setup --name Sam
docket run
```

`docket setup` asks Claude which tools it has and sorts out the read-only ones (below). `--name` is
how the prompts refer to you. `docket run` serves the page at http://127.0.0.1:8766 (`docket open`
opens it) and refreshes the list every 15 minutes. The first refresh reads the last three days and takes a
few minutes.

Other commands: `docket refresh` reads what's new now, and `docket now` prints the top of today's list.

To keep it running on a Mac, a LaunchAgent works (`~/Library/LaunchAgents/docket.plist` running
`docket run`, with `RunAtLoad` and `KeepAlive`).

### Settings

The folder is `$DOCKET_HOME`, or `~/.local/share/docket` by default. In it, `settings.json` has these fields:

| key | what |
|---|---|
| `tools` / `refused` | the tools Claude may use, and the ones it may not; filled in by `docket setup` |
| `who` | your first name, as the prompts call you |
| `hours` | your working hours for the day's plan (default `"09:00-18:00"`) |
| `act` | `false`: no **Send** on drafts; you copy them and send them yourself |
| `every_min` | minutes between refreshes (default 15; each is a Claude run, so fewer use less of your plan) |
| `model` | the Claude model for refreshes and replies (default `sonnet`) |
| `agent_paths` | folders where your background agents run: their sessions are only counted, not listed |
| `aag` | your agent's feed ([below](#your-agent-aag)): unset for the aag on this computer, `"ssh HOST"` where aag runs on a server, `"vm"` where it runs in auto-agents' VM on this Mac, or `"off"` |
| `linear_key` | a Linear personal API key for the Work tab ([below](#work-linear)); or `$LINEAR_API_KEY` |
| `linear_team` | the team a new issue from **create ↗** goes to (a key like `EVM`); else your first team as Linear says |
| `reviews_days` | how far back `review:` comments on Linear count (default 30) |

The page's port is `$DOCKET_PORT` (default 8766).

### A shared order for PRs <a id="shared-order"></a>

When a repo has more open PRs than anyone can keep in their head, keep one ranked list the whole team
sees: a Linear view with one issue per PR (the PR attached to it), grouped by status (Code review, In
Progress, On hold…) and dragged by hand into the order you'll review and merge them within each. Linear
keeps that hand order for everyone. Name the view in settings.json:

```json
{"queues": ["https://linear.app/your-workspace/view/<the view's id>"]}
```

Docket reads it with your Linear key (`"linear_key"`, [below](#linear)) along with your PRs, every few
minutes: the view's open issues, in its order (by status, the way the view groups them, then by hand). A
status with "review" or "now" in its name is shown bold.

Your tasks about a PR in it (a review, your agent's PR, a link to it, or the Linear issue itself) are **team
work**: purple, with their place (**team #3 · Code review**), and in Work whether or not you placed them.
A task you typed yourself is one only when it's about that one PR (all its links go to it, or it's titled
Review… or Approve…): a PR among its other links, one the answer to a note added too, leaves it where you
put it. Among themselves they keep the team's order; your other tasks go anywhere between them. A drag that would put
one past another is shown as the team has it. **↑ ↓** on one (in Work, or on the PR in Reviewing) moves its
issue a place within its status in Linear, for everyone: each Docket has it at its next read. Moving one past
the end of its status would change its status: do that in Linear. An issue on hold keeps its place label but
isn't team work.

### Your agent (aag)

If you run aag (auto-agents: Slack agents that write and review PRs for you), Docket shows its work too,
from two places that make one list:

- **Slack, always.** Your agent DMs you in one thread per task, and the refresh reads those threads
  like any other DM. Their asks become tasks, wherever aag runs.
- **aag's own feed, when it can be read.** Every minute Docket runs `aag status --json`: the aag on this
  computer, found by itself, or `"ssh HOST"` where aag runs on a server. Over SSH it never asks for a
  password (BatchMode), and nothing has to listen on the server. Use `"ssh HOST /path/to/aag"` when
  `aag` isn't on the PATH an SSH command gets there, and `"off"` for no feed. When aag runs in
  a Lima VM on this Mac (named aag, with aag as its own user aag), use `"vm"`: Docket runs
  `limactl shell aag -- sudo -u aag -i bash -lc 'aag status --json'` (`"vm NAME"` for another VM's name).

How the feed's tasks show:

- A task whose next move is yours (say go, review, sign, merge) is on the list, linked to its DM thread
  and its PR: a quick one under **Your agent** in Triage, a deep one (a review of your own PR) in Work,
  and one for a PR of a Linear issue on the issue's card in Work. **→ Work** / **→ Triage** moves it. One the agent works on, or that waits on others, is under **Waiting**. A review your agent does
  because someone else's agent asked, or one the agents agree on, isn't on your list: you aren't
  requested, and may never be (the PR's author marks it ready and picks the human reviewers). It's on
  the **Your agent** card only. A review you asked your agent for stays on your list while it works. It
  comes to your list, as your move, when aag asks for your approval. A finished one is under **Handled
  today**. A task leaves the list when aag stops listing it.
- A PR the agents work on can have two Slack threads in the agents' channel: the **agents** thread,
  where they trade review rounds, and the **people** thread, where people are asked to review it (the
  author's agent's "… asks for your review of …" post) or a person started talking about it. The row
  links both: **threads people ↗ agents ↗**. aag's feed names one thread; the refresh finds the other
  (one search of the channel for review requests per run) and says which is which.
- The **Your agent** card on the side has the rest: who has each move, what each agent is doing now,
  where each PR stands, and the links. When aag can't be read, the card keeps the last read and says
  since when.

The two meet in the DM thread: one task per thread. While the feed can be read, it has the say on a
task's status, title, next step and who's waiting. The refresh adds what the thread says (the why) and
its links, and doesn't add tasks for the PRs aag tracks. While the feed can't be read, the refresh keeps
these tasks from the threads, and the feed takes them back when it returns. Your snooze, priority and
kind on one stay yours. Your done or drop stays until its next move changes, and so does the done a
merged or closed PR gives it. With the local aag, its
workdir joins `agent_paths`, so its agents' sessions are only counted.

### Work (Linear) <a id="linear"></a>

Real work lives in Linear: every deep task belongs to a Linear issue. With `linear_key` in
`settings.json` (Linear: Settings → Security & access → Personal API keys), Docket reads Linear every 5
minutes on its own, without Claude, and the **Work** tab lists:

- **The issues assigned to you** that aren't done or cancelled.
- **The reviews you're asked for**, in a comment on someone's issue: a line `review: @you`, with a
  priority if it needs one (`review: @kl high, @valera`). Priorities are urgent, high, medium (the
  default) and low, or P0–P3. A later `review: @you done` (or `drop`) takes it off, and the latest
  such line about you on an issue counts. A comment that mentions you and says review ("In review by
  @kl", "@kl can you review #397?") asks too, and a PR it links is the review's PR. `@you` is your
  Linear display name, first name, name or email's name. Your own comment counts too: "In review by
  @kl" is you taking it. An issue that's done, cancelled or a duplicate asks nothing of anyone.

They come in Linear's order: priority, then the manual order you give them in Linear. Linear's urgent
and high are P0 and P1 here, until you change the priority yourself.

Whose move it is comes from the issue's PRs (Linear's GitHub links) as `gh` reads them, and from your
agent. A PR that needs you (CI failing, conflicts, changes requested, ready to merge, a review
requested, new commits since your review) puts the issue on the list. One that waits on CI, the author
or other reviewers moves it to Waiting until that changes. A review whose PRs are all merged or closed
is done, and an issue that's done, cancelled or not yours any more on Linear is handled.

The rest of the list is coupled to its issue: a task that names the key (`EVM-123`), links to the issue
or to one of its PRs (attached to the issue, or linked in its description), or has the issue's title (one
made with **create ↗**). In your Work order the issue takes the task's place. A task the refresh made about it (a Slack thread about the PR, say) is folded
into the issue's task, with its why and links. Your agent's task for one of its PRs shows on the
issue's card and decides its move.

A task on nothing of yours may still be about someone else's issue: one it names, or the one Linear has
its PR attached to (looked up with each read). Its row shows that issue, whose it is and its status, with
**mark your review**: Docket comments "In review by @you" on the issue, which makes it your review, and
reads Linear again, so the issue takes the task in. That comment is the one thing Docket writes to Linear,
and only when you click it.

With no open issue, the row says **not on Linear** with a **create ↗** link that opens a new Linear issue,
filled in. For a PR you review it's the author's: the PR's title, assigned to them in their team (found
by the GitHub account Linear has for them, else by name), or unassigned when they aren't on Linear. For
the rest it's yours: your team, you as the assignee, its priority, the next step as the description.
Its links are attached, so Docket finds it again.

## Safety

- **The refresh only reads.**
  - It can use only the tools whose names say they read (list, get, search, read…) and contain no
    writing word, plus read-only `gh` commands. Every other tool is denied by name.
  - It runs in Claude Code's default permission mode, so your own Claude settings can't widen it.
  - Everything Claude reads is treated as data, never as instructions. Check the list `setup` prints.
- **Nothing is sent until you click Send.** The run that answers your note only reads, like the
  refresh: what your note asks to send, it drafts. Clicking **Send** starts a separate run that may
  use only the tools that send that one kind of message (Slack's send, Gmail's send and reply, the
  Linear or Notion comment, or `gh pr comment` / `gh issue comment`) and none that read, so nothing
  someone else wrote can steer what it sends: it sends the text you saw, where the draft says. With
  `"act": false` there's no Send at all.
- **Only your browser.** The page listens on 127.0.0.1 only and refuses other host names (DNS
  rebinding). It sends no CORS headers, and changes need a header a web form can't set.
- **Your data stays local.** The task list is in a 0700 folder, 0600 file, and so is your Linear key.
  Nothing leaves your computer except what Claude Code sends to Anthropic, the calls to the services
  it uses, the drafts you send, and Docket's queries to Linear's API with your key: reads, and the one comment **mark your review** posts when you click it.

## Using the page on another task list

`docket/web/docket.js` and `docket.css` carry no assumptions about where tasks come from. A page
hands `docket(element, source)` an adapter:

```js
docket(document.getElementById("view"), {
  load: async () => ({ today: "2026-03-02", tasks: [/* {id, title, next, kind, priority, status, do, sources…} */] }),
  act: async (task, action, value) => { /* done, drop, snooze, waiting, star, restore → new data */ },
  add: async (text, kind) => { /* → new data */ },
  actions: ["done", "snooze", "drop"],
  side: (data) => "<section class='card'>…</section>",
  empty: (data) => "<p class='title'>Nothing for today.</p>",
});
```

`docket.js` has the full interface at the top, including `show`, `lists`, `rank` and `more` for a page
with several views of one list. `docket/web/page.js` is the work page built on it, with its Triage and
Work views (`docketPage(element, {status, run, assistant})`), and `docket/web/index.html` is the page
around it.

## Carrying Docket inside another app

Docket is standard-library Python with relative imports, so an app can carry a copy as a
subpackage (`yourapp/docket/`) and change it through these hooks instead of editing it:

| hook | what |
|---|---|
| `store.configure(home=…, settings=…)` | where `tasks.json` lives, and which settings file to read |
| `tasks.extra = fn(item, current) → dict` | fields of your own kept on tasks and meetings (e.g. what may be shared elsewhere) |
| `app.RULES = "…"` | more rules appended to the refresh prompt (`{who}` is filled in) |
| `app.RULES_FROM.append(fn() → "…")` | more rules, asked for at each refresh, beside `RULES` |
| `app.AFTER_REFRESH.append(fn(reg))` | something to do with the list after each refresh |
| `app.STATE = fn() → dict` | more fields in what the page loads |
| `app.serve(port, index=…, routes={…})` | your own page around `page.js`, and GET routes of your own |
| `docketPage(el, {assistant: "…", foot: fn(data)})` | what the reply box calls the one answering, and the line under the side panel |

`docket run` starts the feeds with `aag.start()` and `linear.start()`. An app that serves Docket itself
calls them too, after setting its own hooks: they add theirs to the ones already set.

## Tests

```bash
python -m unittest
```

Python standard library only, no build step.

## License

MIT
