# Changelog

The version number tracks the `mcptask_runner` binary the gem ships, so the
entries below describe wrapper changes only. Binary changes are listed in the
[mcptask-releases](https://github.com/jchsoft/mcptask-releases/releases)
release notes for the same tag.

## Unreleased

Nothing yet.

## 0.3.60

Full binary notes in
[mcptask-releases v0.3.60](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.60).

**Upgrading starts with one command.** `mcptask_runner update --self` replaces the binary. The bundled `.claude/` assets did not change, so nothing on that account asks for a bare `update` in the projects — the sections below say whether anything else does. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it.

No wrapper changes.

Binary changes carried by this version:

- The self-operation gate reads an anchored path as a path
- `join` clones again over a clone that never finished
- Leaving a project switches its job off; coming back switches it on
- The host agent reports a machine status
- `join` runs the project's `setup` command
- `host run`: a machine joins a new project by itself
- A new project needs nothing from a person
- `join`: clone a project and install its runner with no question
- `host init`: set up a machine once, in the folder for its projects
- The machine status names a developer project with no repository URL
- `join` refuses by name over a variable the machine lacks
- The idle sweep waits out a git host that drops the connection

## 0.3.59

Full binary notes in
[mcptask-releases v0.3.59](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.59).

**Upgrading takes two commands, and this time the second one is required.** `mcptask_runner update --self` replaces the binary; then a bare `mcptask_runner update` in every project on the host. It moves the project's identity from `CLAUDE.md` into `config/mcptask_runner.yml`, takes back what an earlier `init` wrote into `CLAUDE.md`, `AGENTS.md` and `.claude/settings.local.json`, and refreshes the bundled helpers (helpers/test_lock). Until it has run, a run in that project refuses to start and names `update`. Run it while no runner is working that checkout, then commit the changed `CLAUDE.md` and a removed `AGENTS.md`. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it. A harness profile override that still has an `install.permissions` section no longer loads: delete the section.

No wrapper changes.

Binary changes carried by this version:

- A refusal by the machine no longer files a bug piece
- An expired CLI login no longer files a bug piece
- A sleeping machine no longer files a bug piece
- `init` no longer touches `.claude/settings.local.json`
- `update` moves an older install off CLAUDE.md, AGENTS.md and settings.local.json
- `workflow` handles review comments before it takes a task
- `init --local` keeps the runner's files out of the repository
- The project's identity moves from CLAUDE.md into `config/mcptask_runner.yml`
- `init` writes no AGENTS.md
- The test lock says how long its holder expects to hold it

## 0.3.58

Full binary notes in
[mcptask-releases v0.3.58](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.58).

**Upgrading takes two commands.** `mcptask_runner update --self` replaces the binary; then a bare `mcptask_runner update` in every project on the host, because the bundled `.claude/` assets changed (skills/mcptask-read/SKILL.md). Run it while no runner is working that checkout. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it.

No wrapper changes.

Binary changes carried by this version:

- A Story that gains subtasks during its first task is no longer reported as unmerged
- A stop between two tasks no longer leaves a CLI behind
- A task's surroundings are read before planning
- A task's Story is named, and read with its subtasks
- Every subtask of a Story reads the Story
- No bug piece for a triage that a short outage stopped
- A declined urgent bug is not pinned and run again
- One host carries a Story's merge, and the other no longer reports it failed
- `/mcptask-read` shows the parent, the blockers and the whole description

## 0.3.57

Full binary notes in
[mcptask-releases v0.3.57](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.57).

**Upgrading takes two commands.** `mcptask_runner update --self` replaces the binary; then a bare `mcptask_runner update` in every project on the host, because the bundled `.claude/` assets changed (helpers/test_lock). Run it while no runner is working that checkout. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it.

No wrapper changes.

Binary changes carried by this version:

- A merged migration finishes in a checkout with local changes, and the old manifest version line is put back (#16171)
- `migrate` outside a runner project says so, and still does the machine's part (#16158)
- Releasing the shared test lock no longer breaks an acquire in progress (#16163)
- A migration that cannot reach the git host waits instead of filing a bug (#16169)
- A migration's pull request merges without a person when it changes only the runner's own files (#16168)
- The card's task line is in the user's language and names the waiting task (#16179)

## 0.3.56

Full binary notes in
[mcptask-releases v0.3.56](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.56).

**Upgrading takes two commands.** `mcptask_runner update --self` replaces the binary; then a bare `mcptask_runner update` in every project on the host, because the bundled `.claude/` assets changed (helpers/test_lock). Run it while no runner is working that checkout. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it.

No wrapper changes.

Binary changes carried by this version:

- A release does its own upgrade steps: migrations (#16122)
- An edit_failures stall says what state the file was in (#16124)
- A slowed or sleeping machine is measured and reported, and the work goes on (#16121)
- The dashboard's Stop and Skip reach a waiting runner (#16073)
- The skills' version stamp stays out of git, and a half-merged manifest is named (#16115)
- The shared test lock takes turns (#16106)
- A runner waiting for the shared test lock asks it every 20 seconds (#16105)
- A child that says mcptask.online refused it is waited out, not filed as a bug (#16114)
- The runner's own card lines and notes are all in the user's language (#16075)
- The host conditions on the card speak the user's language, and a held test lock reads as a wait (#16031)
- The install's waits and its conclusion speak the user's language (#16071)
- init no longer asks for the project's work steps; two flags write them (#16076)
- The preflight closes a task only on a merged pull request that names it as its own (#16099)

## 0.3.55

Full binary notes in
[mcptask-releases v0.3.55](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.55).

**Upgrading starts with one command.** `mcptask_runner update --self` replaces the binary. The bundled `.claude/` assets did not change, so nothing on that account asks for a bare `update` in the projects — the sections below say whether anything else does. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it.

No wrapper changes.

Binary changes carried by this version:

- A held shared test lock no longer files a bug piece (#15996)
- Reports for people are short and in the user's language, not only hand-offs (#16017)
- The self-kill rules no longer refuse kills of what only shares the runner's name (#15937)
- A red bin/ci the change did not cause no longer loops the task (#16016)
- A progress log that fails is retried after a wait, not turned into an error at once (#15956)
- A stalled, overflowed or MCP-blocked run no longer leaves the test lock held (#15957)
- An account with no credit is waited out on the card, not filed as a bug (#15974)
- The card always shows the step in progress: the anchor asks for it and the plan watchdog enforces it (#15997)
- A Codex project whose `.codex/config.toml` does not declare mcptask-online is refused at start (#15998)
- A skill's body no longer appears on the card as the child's words (#16015)

## 0.3.54

Full binary notes in
[mcptask-releases v0.3.54](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.54).

**Upgrading takes two commands.** `mcptask_runner update --self` replaces the binary; then a bare `mcptask_runner update` in every project on the host, because the bundled `.claude/` assets changed (helpers/test_lock). Run it while no runner is working that checkout. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it.

No wrapper changes.

Binary changes carried by this version:

- Codex runs get the pre-tool gate: the plan watchdog, the progress gate and the self-kill rules (#15910)
- OpenCode children get the pre-tool gate too, through a runner-supplied plugin (#15909)
- A hand-off to a person is one plain action, in that person's language (#15929)
- The plan watchdog: Claude Code children cannot work against a wrong TODO list (#15908)
- The snapshot carries the run's phase (#15905)
- A test lock held by another project is waited out by the runner, not by a paid child (#15870)
- A second host refusal in one project is no longer hidden under the first (#15739)
- A last_resort run cut short by the quota or the machine keeps the task's one escalation (#15769)
- The child is told what to do with the new messages a tool response carries (#15845)
- A message posted to the running task is kept on disk for its CLI (#15846)
- Claude Code is handed a mid-run message at its next tool call (#15847)
- A git read the host slept through is read again once, not reported (#15868)
- The snapshot names the project by id (#15255)
- An error verdict keeps the child's words, and a task that keeps coming back already_done waits for the task server (#15869)
- A Cloudflare block page in front of authentication is waited out, not filed as a bug (#15871)
- A long task no longer skips its CI gate after 70 minutes (#15872)

## 0.3.53

Full binary notes in
[mcptask-releases v0.3.53](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.53).

**Upgrading takes two commands.** `mcptask_runner update --self` replaces the binary; then a bare `mcptask_runner update` in every project on the host, because the bundled `.claude/` assets changed (skills/memory-search/SKILL.md). Run it while no runner is working that checkout. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it.

No wrapper changes.

Binary changes carried by this version:

- Start now on a runner waiting for the queue (#15160)
- Optional `models.last_resort` level (#14990)
- `init` and `update` start git less often (#15157)
- memory-search skill: note IDs and ratings (#15148)
- A machine that cannot start processes is one condition and one report
- Claude Code 2.1.322's expired login waits on the card, and a refused triage keeps the CLI's words
- A permission refusal from mcptask.online for one piece is not the machine's
- A task that failed twice on genius gets one `last_resort` run (#14991)
- The card says when a run is the last-resort one (#14992)
- The last-resort run is tested end to end (#14993)
- A script run takes away the temp file a killed save of `init`'s answers left (#15342)

## 0.3.52

Full binary notes in
[mcptask-releases v0.3.52](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.52).

**Upgrading starts with one command.** `mcptask_runner update --self` replaces the binary. The bundled `.claude/` assets did not change, so nothing on that account asks for a bare `update` in the projects — the sections below say whether anything else does. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it.

No wrapper changes.

Binary changes carried by this version:

- Waiting on a background command no longer freezes the card or kills the run

## 0.3.51

Full binary notes in
[mcptask-releases v0.3.51](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.51).

**Upgrading takes two commands.** `mcptask_runner update --self` replaces the binary; then a bare `mcptask_runner update` in every project on the host, because the bundled `.claude/` assets changed (baseline_permissions.json, skills/attach-pasted-image/SKILL.md, skills/mcptask-write/SKILL.md, skills/memory-search/SKILL.md, skills/pr/SKILL.md). Run it while no runner is working that checkout. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it.

No wrapper changes.

Binary changes carried by this version:

- Every variable the MCP configuration names is asked for, and named on the card
- A project's own steps before and after every task
- The scheduled run sees the tools your terminal sees
- An install refused at the push recovers once write access is granted
- A pull request that fell behind its base is updated, checked again and merged
- `init` and `update` no longer undo a project's own changes
- `init` on a bash host no longer cuts `~/.profile` off
- A screenshot pasted into Claude Code can be attached to a task
- A task whose whole change stays on the machine can be finished

## 0.3.50

Full binary notes in
[mcptask-releases v0.3.50](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.50).

**Upgrading takes two commands.** `mcptask_runner update --self` replaces the binary; then a bare `mcptask_runner update` in every project on the host, because the bundled `.claude/` assets changed (skills/mcptask-read/SKILL.md). Run it while no runner is working that checkout. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it.

**The gem's own line in `rake mcptask_runner:install` / `:update` now takes the shape of init's screen** (Story 14828). It is the first line of that screen, so it speaks the same line kinds, glyphs and codes as the Go binary's output after it:

- `✓ mcptask_runner 0.3.50 installed into ~/.mcptask/bin` (green), with `(was 0.3.49)` when it replaced an older one, or `✓ mcptask_runner 0.3.49 is already current` when the installed copy already held this version. The old `installed ... (replacing 0.3.49)` with the same version on both sides said nothing.
- `! ...` for a warning the run goes on after (`MCPTASK_RUNNER_BIN` is set, a newer binary is kept): orange `\e[38;5;208m` when `TERM` contains `256color` or `COLORTERM` is set, else yellow. These were yellow with no glyph.
- `✗ ...` (red) with the step to take when the binary is missing from the gem or the copy fails; the error is still raised after the line.
- The `[mcptask_runner]` prefix is gone, and the home directory is shown as `~`.
- Colour only on a terminal, never with `NO_COLOR` non-empty; `MCPTASK_RUNNER_COLOR` keeps its meaning. With colour off the text is plain, glyphs included.
- Task names and argument forms are unchanged, and so is how the binary is exec'd.

Binary changes carried by this version:

- Re-check now: the card checks a host problem at once
- Each token variable gets its own export file
- A runner may now sit retrying instead of ending its day
- `init` says whose role is missing, and where
- The `mcptask-read` skill downloads attachments with the signed link only
- `init` speaks in colour on a terminal
- `init` runs in four sections, each with one green line
- `update` speaks the same line kinds as `init`
- The install has a bad day of its own
- Every warning and refusal of `init` is a named exception, orange or red, with its step
- An interrupted `init` continues at its last unanswered question
- `init` on an installed project sums it up and asks one question
- A kill never empties a file
- `init` is tested through a real terminal
- What `init` says before it has a screen is painted too
- The scheduled job runs on the days you choose, and `--force` repairs an old one
- The card carries the scheduled job's plan

## 0.3.49

Full binary notes in
[mcptask-releases v0.3.49](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.49).

**Upgrading takes two commands.** `mcptask_runner update --self` replaces the binary; then a bare `mcptask_runner update` in every project on the host, because the bundled `.claude/` assets changed (helpers/check_test_lock, skills/test-runner/SKILL.md). Run it while no runner is working that checkout. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it.

No wrapper changes.

Binary changes carried by this version:

- `init` asks which project this is
- `init` switches the job on
- The install's task logs its progress without a refusal
- `init` stops asking what it can find out
- `init` keeps its details in a log
- A CLI that exits 127 is reported as not found
- A bug report attaches only the current run's record
- The story sweep rides out a dropped connection
- `pr merge` carries a tree-identical head's statuses to the merge commit
- `init` recognises an Xcode project
- Two reports stop blaming the child for what happened outside it
- An mcptask.online outage no longer ends the day
- A triage that cannot reach its tools is waited out
- A panic in a background goroutine is reported like a loop panic
- The daily loop keeps working when a bug report is refused
- An urgent bug on a dirty branch waits for a person instead of ending the run
- A usage limit that outlasts the runner's waits no longer ends the day
- A report no longer lists a settings file the project never had
- One host refusal is one bug piece a day
- Git credentials origin refuses are waited out, not filed
- A refused task waits for a person, and the child no longer looks for a way in
- A step only a person can take becomes that person's task
- A Stop from the card during a Story's merge pauses the runner, not ends it
- The banner says where the runner's own failures go; a refused card is said in the log

## 0.3.48

Full binary notes in
[mcptask-releases v0.3.48](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.48).

**Upgrading starts with one command.** `mcptask_runner update --self` replaces the binary. The bundled `.claude/` assets did not change, so nothing on that account asks for a bare `update` in the projects — the sections below say whether anything else does. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it.

No wrapper changes.

Binary changes carried by this version:

- init asks which coding CLI to use (#14405)

## 0.3.47

Full binary notes in
[mcptask-releases v0.3.47](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.47).

**Upgrading starts with one command.** `mcptask_runner update --self` replaces the binary. The bundled `.claude/` assets did not change, so nothing on that account asks for a bare `update` in the projects — the sections below say whether anything else does. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it.

No wrapper changes.

Binary changes carried by this version:

- workflow reads reviews on GitLab and Bitbucket too (#14053)
- A machine that refuses the work is waited out, not ended on
- A read of the runner's own source is no longer refused (#14072)

## 0.3.46

Full binary notes in
[mcptask-releases v0.3.46](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.46).

**Upgrading starts with one command.** `mcptask_runner update --self` replaces the binary. The bundled `.claude/` assets did not change, so nothing on that account asks for a bare `update` in the projects — the sections below say whether anything else does. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it.

No wrapper changes.

Binary changes carried by this version:

- `today` waits on an empty queue instead of exiting
- The `today` mode is now called `pr_only`; `today` still works
- Whatever stops the runner is on its card; a CLI that cannot start is waited out
- `workflow` is a scheduled mode: tasks, and the review comments on your pull requests

## 0.3.45

Full binary notes in
[mcptask-releases v0.3.45](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.45).

**Upgrading starts with one command.** `mcptask_runner update --self` replaces the binary. The bundled `.claude/` assets did not change, so nothing on that account asks for a bare `update` in the projects — the sections below say whether anything else does. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it.

No wrapper changes.

Binary changes carried by this version:

- Stopping the runner reaches a piece request that hangs
- Stopping the runner reaches a story-branch read that hangs

## 0.3.44

Full binary notes in
[mcptask-releases v0.3.44](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.44).

**Upgrading starts with one command.** `mcptask_runner update --self` replaces the binary. The bundled `.claude/` assets did not change, so nothing on that account asks for a bare `update` in the projects — the sections below say whether anything else does. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it.

No wrapper changes.

Binary changes carried by this version:

- A CLI that was never signed in is waited out too ([#13842](https://mcptask.online/jchsoft/tasks/13842))
- A quota endpoint that does not answer no longer ends the working day
- Stopping the runner reaches a quota request that hangs
- Stop and Start from the dashboard ([#13840](https://mcptask.online/jchsoft/tasks/13840))

## 0.3.43

Full binary notes in
[mcptask-releases v0.3.43](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.43).

**Upgrading starts with one command.** `mcptask_runner update --self` replaces the binary. The bundled `.claude/` assets did not change, so nothing on that account asks for a bare `update` in the projects — the sections below say whether anything else does. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it.

No wrapper changes.

Binary changes carried by this version:

- The stress day no longer demands a refusal of a command that was never sent ([#13809](https://mcptask.online/jchsoft/tasks/13809))
- An expired CLI login is waited out, not a lost day ([#13827](https://mcptask.online/jchsoft/tasks/13827))

## 0.3.42

Full binary notes in
[mcptask-releases v0.3.42](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.42).

**Upgrading starts with one command.** `mcptask_runner update --self` replaces the binary. The bundled `.claude/` assets did not change, so nothing on that account asks for a bare `update` in the projects — the sections below say whether anything else does. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it.

No wrapper changes.

Binary changes carried by this version:

- A piece assigned to somebody else stays skipped until it is reassigned ([#13736](https://mcptask.online/jchsoft/tasks/13736))
- A refused dashboard redial is retried within seconds, not a window later ([#13776](https://mcptask.online/jchsoft/tasks/13776))

## 0.3.41

Full binary notes in
[mcptask-releases v0.3.41](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.41).

**Upgrading starts with one command.** `mcptask_runner update --self` replaces the binary. The bundled `.claude/` assets did not change, so nothing on that account asks for a bare `update` in the projects — the sections below say whether anything else does. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it.

No wrapper changes.

Binary changes carried by this version:

- A Story merges on a repository that allows squash merges only ([#13718](https://mcptask.online/jchsoft/tasks/13718))
- A piece assigned to somebody else is never worked (task #13635)
- An operator's stop is no longer swallowed after a refused self-operation (task #13636)
- A dashboard socket lost twice in 30 s is redialled (task #13639)
- The STORY MERGE step accepts a squash on a squash-only repository (task #13725)
- The log names the method a merge used; the Story merge joins the bad-day test ([#13731](https://mcptask.online/jchsoft/tasks/13731))
- Killing a child waits until its whole process group is gone (task #13730)

## 0.3.40

Full binary notes in
[mcptask-releases v0.3.40](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.40).

**Upgrading starts with one command.** `mcptask_runner update --self` replaces the binary. The bundled `.claude/` assets did not change, so nothing on that account asks for a bare `update` in the projects — the sections below say whether anything else does. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it.

No wrapper changes.

Binary changes carried by this version:

- The progress gate (task #13634)

## 0.3.39

Full binary notes in
[mcptask-releases v0.3.39](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.39).

**Upgrading starts with one command.** `mcptask_runner update --self` replaces the binary. The bundled `.claude/` assets did not change, so nothing on that account asks for a bare `update` in the projects — the sections below say whether anything else does. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it.

No wrapper changes.

Binary changes carried by this version:

- A task can no longer stop the runner from the inside
- A LaunchAgent rewritten by plutil is carried forward, and its start is read ([#13593](https://mcptask.online/jchsoft/tasks/13593))
- An idle runner's card comes back after a server restart ([#13589](https://mcptask.online/jchsoft/tasks/13589))
- A quota-endpoint outage during a task no longer ends the run

## 0.3.38

Full binary notes in
[mcptask-releases v0.3.38](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.38).

**Upgrading starts with one command.** `mcptask_runner update --self` replaces the binary. The bundled `.claude/` assets did not change, so nothing on that account asks for a bare `update` in the projects — the sections below say whether anything else does. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it.

No wrapper changes.

Binary changes carried by this version:

- A crash, logout or reboot during the day no longer costs the rest of it
- The project's `@next` URI matches the server's template ([#13568](https://mcptask.online/jchsoft/tasks/13568))

## 0.3.37

Full binary notes in
[mcptask-releases v0.3.37](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.37).

**Upgrading starts with one command.** `mcptask_runner update --self` replaces the binary. The bundled `.claude/` assets did not change, so nothing on that account asks for a bare `update` in the projects — the sections below say whether anything else does. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it.

No wrapper changes.

Binary changes carried by this version:

- Story branches are on by default
- A live story branch binds every host
- A finished Story is merged even when its last task did not know it was last

## 0.3.36

Full binary notes in
[mcptask-releases v0.3.36](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.36).

**Upgrading starts with one command.** `mcptask_runner update --self` replaces the binary. The bundled `.claude/` assets did not change, so nothing on that account asks for a bare `update` in the projects — the sections below say whether anything else does. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it.

No wrapper changes.

Binary changes carried by this version:

- A feature catalog the website renders ([Task #13451](https://mcptask.online/jchsoft/tasks/13451))
- Every release carries `catalog.yml` as an asset ([#13454](https://mcptask.online/jchsoft/tasks/13454))
- The catalog and the code may not disagree ([Task #13453](https://mcptask.online/jchsoft/tasks/13453))

## 0.3.35

Full binary notes in
[mcptask-releases v0.3.35](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.35).

**Upgrading starts with one command.** `mcptask_runner update --self` replaces the binary. The bundled `.claude/` assets did not change, so nothing on that account asks for a bare `update` in the projects — the sections below say whether anything else does. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it.

No wrapper changes.

Binary changes carried by this version:

- Story branches: a Story reaches main in one merge (opt-in) ([Story #13009](https://mcptask.online/jchsoft/stories/13009))

## 0.3.34

Full binary notes in
[mcptask-releases v0.3.34](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.34).

**Upgrading starts with one command.** `mcptask_runner update --self` replaces the binary. The bundled `.claude/` assets did not change, so nothing on that account asks for a bare `update` in the projects — the sections below say whether anything else does. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it.

No wrapper changes.

Binary changes carried by this version:

- A host with Claude Code's read block on refuses to start ([#13168](https://mcptask.online/jchsoft/tasks/13168))
- A Sonnet card shows the whole plan, not 0/1 ([#13424](https://mcptask.online/jchsoft/tasks/13424))

## 0.3.33

Full binary notes in
[mcptask-releases v0.3.33](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.33).

**Upgrading takes two commands.** `mcptask_runner update --self` replaces the binary; then a bare `mcptask_runner update` in every project on the host, because the bundled `.claude/` assets changed (baseline_permissions.json). Run it while no runner is working that checkout. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it.

- `mcptask_runner:install` and `:update` (through the binary, from the next
  release) write `~/.mcptask_env.d/runner_path`, putting `~/.mcptask/bin` on
  PATH for terminals and coding CLIs started by hand. README says so.

Binary changes carried by this version:

- A run the host refused is filed as a bug, not set aside quietly ([#13139](https://mcptask.online/jchsoft/tasks/13139))
- Test and CI logs stay readable when reads outside the project are blocked ([#13137](https://mcptask.online/jchsoft/tasks/13137))
- The end of the workday stops the next task, not just an empty queue ([#13076](https://mcptask.online/jchsoft/tasks/13076))
- Auto-squash no longer merges a pull request that no CI has passed ([#13089](https://mcptask.online/jchsoft/tasks/13089))
- A crash on a customer's runner files a bug piece in the customer's own project ([#13090](https://mcptask.online/jchsoft/tasks/13090))
- `mcptask_runner` on PATH for a coding CLI you start yourself ([#13123](https://mcptask.online/jchsoft/tasks/13123))
- A scheduled job set up through npx no longer points into npm's cache ([#13095](https://mcptask.online/jchsoft/tasks/13095))
- Elapsed times count the hours the Mac slept ([#13132](https://mcptask.online/jchsoft/tasks/13132))
- A piece name with braces no longer stops the day ([#13121](https://mcptask.online/jchsoft/tasks/13121))
- Adopting the bundle's runner now updates the binary the scheduled job runs ([#13133](https://mcptask.online/jchsoft/tasks/13133))

## 0.3.32

Full binary notes in
[mcptask-releases v0.3.32](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.32).

**Upgrading starts with one command.** `mcptask_runner update --self` replaces the binary. The bundled `.claude/` assets did not change, so nothing on that account asks for a bare `update` in the projects — the sections below say whether anything else does. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it.

No wrapper changes.

Binary changes carried by this version:

- A second `bundle update` in one day is taken up too ([#12905](https://mcptask.online/jchsoft/tasks/12905))
- A refused push ends the task; it is no longer worked around ([#12903](https://mcptask.online/jchsoft/tasks/12903))
- An expired trial stops the runner with one line instead of spinning ([#12953](https://mcptask.online/jchsoft/tasks/12953), [#12967](https://mcptask.online/jchsoft/tasks/12967))
- A fan-out of subagents over one file is no longer killed as a loop ([#12966](https://mcptask.online/jchsoft/tasks/12966))
- `ollama launch` works again, and a CLI that cannot start says so ([#12965](https://mcptask.online/jchsoft/tasks/12965))

## 0.3.31

Full binary notes in
[mcptask-releases v0.3.31](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.31).

**Upgrading is two commands this once.** `mcptask_runner update --self` replaces the binary. Then a bare `mcptask_runner update` once in every project on the host (it also stamps the machine's helper home) — not because the bundled `.claude/` assets changed (they did not), but because this tag starts recording which version installed them, and until that record exists every run start prints a WARN and leaves the files alone; see "The installed skills and helpers follow the binary by themselves" below. From then on installing a new binary is enough. A runner idling in a wait keeps the old binary until its next task or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then `kickstart` on macOS), so restart it.

No wrapper changes.

Binary changes carried by this version:

- The installed skills and helpers follow the binary by themselves
- Run logs and bug-report attachments no longer carry escape codes
- The release is one script
- A child that forks subagents in the foreground is no longer killed at five minutes
- A transient 500 from the API no longer ends the day
- A running runner takes up a newly installed binary between tasks
- The story loop asks the server which subtask is next

## 0.3.30

Full binary notes in
[mcptask-releases v0.3.30](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.30).

**Upgrading takes two commands.** `mcptask_runner update --self` replaces the
binary; then a bare `mcptask_runner update` in every project on the host,
because the bundled `pr` skill changed — it now names the shape of the task
link a pull request must carry and tells the agent to copy the one the
CREATE PULL REQUEST step prints. Run it while no runner is working that
checkout. A runner idling in a wait keeps the old binary until its next task
or a restart (`launchctl kill SIGTERM`, wait for the job to stop, then
`kickstart` on macOS), so restart it.

No wrapper changes.

Binary changes carried by this version:

- **`init` can be told “no scheduled job”.** The scheduled-job prompt offers
  `3) none — no scheduled job, start the runner by hand`, and a provisioning
  script says the same with `--mode none`; any other answer than 1 or 2 used
  to fail an install whose every earlier step had succeeded (task #12790).
- **The end of `init` can be read without reading every word.** On a
  terminal each `[Installer]` line is painted by what it is — paths,
  commands and values keep the terminal’s colour, explanations are dimmed,
  the things to do stand out.
- **A pull request without a task link is refused where no template would
  catch it.** On a project with no pull-request template `pr create` refuses
  a description that carries no `https://mcptask.online/<account>/tasks/<id>`
  link, before the host is asked, naming the shape; the CREATE PULL REQUEST
  step prints the task’s link finished. A project with a template is
  unchanged (task #12865).

## 0.3.29

Full binary notes in
[mcptask-releases v0.3.29](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.29).

**Upgrading takes two commands.** `mcptask_runner update --self` replaces the
binary; then a bare `mcptask_runner update` in every project on the host,
because the bundled `pr` skill changed — it now tells the agent to write the
pull-request body under the project template’s own headings. Run it while no
runner is working that checkout. A runner idling in a wait keeps the old
binary until its next task or a restart (`launchctl kill SIGTERM` +
`kickstart` on macOS), so restart it.

No wrapper changes.

Binary changes carried by this version:

- **A stalled task really does come back on the strongest model.** The loop
  remembers what stalled today and on which tier: a piece that stalled on a
  weaker tier runs on genius the next time triage picks it, whatever triage
  recommends, and a piece that stalls *on* genius goes on the skip list for
  the rest of the day, like a failed one (task #12613).
- **A blocked subtask no longer costs a session to discover.** Every prompt
  that walks a Story’s subtasks excludes blocked ones where the selection is
  made, using the server’s machine fields (`is_blocked`, `task_state_code`,
  `blocked_by`, …) where they are sent. A Story whose remaining subtasks are
  all blocked ends the story loop with `no_more_tasks` and a message naming
  the pieces and their blockers (task #12568).
- **`pr create` refuses a description that ignores the project’s template.**
  It reads the template the prompt names — GitHub’s or GitLab’s convention,
  or `pr_template: path:` — and refuses a body missing any heading the
  template does not mark `(optional)`, before the host is asked. The refusal
  names the missing sections and prints the template’s skeleton (task
  #12599).

## 0.3.28

Full binary notes in
[mcptask-releases v0.3.28](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.28).

**Upgrading is one command plus a restart.** `mcptask_runner update --self`
replaces the binary. A runner idling in a wait keeps the old one until its
next task or a restart (`launchctl kill SIGTERM` + `kickstart` on macOS), so
restart it. No bundled asset changed; no bare `update` is needed.

No wrapper changes.

Binary changes carried by this version:

- **A job started with `ignore_quota: true` now wakes up on an assignment.**
  Such a job never read its user profile, so its event stream had no user id,
  ignored every assignment broadcast and logged `Assignment event ignored:
  this runner does not know its own user id yet` on each one, all day, while
  the card on mcptask.online named the user. The profile is now read on every
  start; `ignore_quota` only decides whether the working-hours flag is applied
  (task #12473).

## 0.3.27

Full binary notes in
[mcptask-releases v0.3.27](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.27).

**Upgrading takes two commands.** `mcptask_runner update --self` replaces the
binary; then a bare `mcptask_runner update` in any one project on the host,
because the bundled `pr` skill and the permission baseline both changed. Run it
while no runner is working that checkout.

Wrapper changes:

- **`mcptask_runner:install` forwards `--cli` and `--git-host`.** Either as
  rake args — `rake "mcptask_runner:install[--cli codex,--git-host bitbucket]"` —
  or as `CLI=codex GIT_HOST=bitbucket rake mcptask_runner:install`; env wins on
  a tie. `update` takes no flags; re-run `install` to change them. A project
  without a `harness:` line is refused by name, and `mcptask_runner:update`
  writes `harness: claude` once for a legacy install so it gets through.

Binary changes carried by this version:

- **GitLab is a third git host**, driven through the `glab` CLI, which holds
  its own login — nothing for the runner to store. gitlab.com is derived from
  the origin; a self-managed instance sets `git_host: gitlab`. `pr checks`
  prints one row per merge request because GitLab publishes one pipeline
  status. Verified in manual and auto-squash mode on a real gitlab.com project
  (story #12448).
- **`mcptask_runner` is on the child's PATH on every project.** Until now only
  projects with this gem could reach it from inside a task, through Bundler's
  shim; a project without the gem got `exit 127` on every `mcptask_runner pr`
  call (task #12456).
- **A failing `gh` or `glab` repeats what the CLI said** instead of a bare
  `exit status 1` (task #12454).
- **A machine's own pull-request skill no longer outranks the runner.** The
  create step now claims the words "create a pull request"; the stale
  `Skill(pull-request-creator)` approval left the permission baseline
  (task #12455).
- **Adoption works on an rbenv, asdf or mise host** — the bundled gem is found
  through the project's Ruby, not only through `GEM_HOME` (task #12435).

## 0.3.26

No wrapper changes. Full notes in
[mcptask-releases v0.3.26](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.26).

**Upgrading takes two commands again.** `mcptask_runner update --self`
replaces the binary; then a bare `mcptask_runner update` in any one project on
the host, because the bundled `pr` skill gained the review commands. Run it
while no runner is working that checkout.

Binary changes carried by this version:

- **Auto-squash asks the git host whether its checks passed before merging.**
  `mcptask_runner pr checks <n>` sits between the local `bin/ci` gate and the
  merge: SUCCESS or NONE merge, FAILED ends `ci_failed` with the PR left open,
  IN_PROGRESS waits (bounded). A green local gate is no longer permission to
  merge; `status_detail` in the result marker says which verdict applied
  (task #12425, found on the real Bitbucket verification of #12365).
- **The review executors speak `mcptask_runner pr` only.** `pr list --open`
  and `pr reviews <n>` (verdicts and inline notes, on GitHub and Bitbucket)
  replaced the last `gh` calls in any prompt the runner composes (task #12420).
- **`init --home-dir` re-roots the Bitbucket credential** like the mcptask
  token, and a re-run on a Bitbucket project says whether it left the
  credential alone and which variables it wanted (task #12424).
- **Run records say how the attempt ended.** `final_status` in
  `log/runs/run_*.json` carries the verdict (`success`, `ci_failed`,
  `merge_unverified`, …) instead of repeating `processing` (task #12426).
- **A close code the server sent is logged even when the write failure is
  noticed first**; the reader's account gets its own line when the reconnect
  notice already went out (task #12421).

## 0.3.25

No wrapper changes. Full notes in
[mcptask-releases v0.3.25](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.25).

**Upgrading takes two commands again.** `mcptask_runner update --self`
replaces the binary; then a bare `mcptask_runner update` in any one project on
the host, because this version changes the installed data pack: the `pr` skill
is a new file, the baseline permissions are now split per git host, `ci_wait`
reads a new summary shape, and the test-lock helpers changed how a stale lock
is decided. Run it while no runner is working that checkout — the new files
would otherwise land inside somebody's task commit.

Binary changes carried by this version:

- **Bitbucket Cloud projects can be driven.** `git_host: bitbucket` selects a
  REST API 2.0 adapter; `init` derives the host from the origin remote and
  `--git-host` overrides it. Credentials are `BITBUCKET_ACCESS_TOKEN` (Bearer)
  or `BITBUCKET_EMAIL` + `BITBUCKET_API_TOKEN` (Basic), written by `init` to
  `~/.mcptask_env.d/bitbucket_credentials` without clobbering; app passwords
  are refused by name (story #12361, tasks #12362, #12363).
- **Pull requests go through `mcptask_runner pr create|list|view|merge|checks`**
  on every host, with one JSON object on stdout. The prompt no longer names
  `gh`; a bundled skill `pr` carries the commands; the PR number reaches the
  card and the merge verification from that JSON on all three harnesses. The
  `gh` and github.com approvals are installed only into a GitHub project, the
  Bitbucket ones only into a Bitbucket one; the `.github` PR template default
  applies to GitHub alone (task #12364). Conformance drives a scripted
  Bitbucket host in manual and auto-squash (task #12365). Verification on a
  real Bitbucket workspace is still pending.
- **An API refusal is named instead of retried** — a retired model, a signed-out
  CLI or a hard usage cap ends the run under `api_error` with the CLI's own
  words, on Claude Code, Codex and OpenCode alike, instead of three marker
  retries and an empty bug piece (tasks #12405, #12406, #11850, #12417).
- **The test lock is stale only when nothing it stands for is alive.** The
  15-minute age rule and the 10-second fuse are gone; `test_lock status` says
  which case a lock is in (tasks #11852, #12402); the lock guard no longer
  refuses a command that merely names a test run (task #11674).
- **`/ci-runner` reads a `bin/ci` that prints per-step lines and no summary
  block**, such as a stock Rails 8.1 `ActiveSupport::ContinuousIntegration`
  (task #12413).
- A `once_dry` run on a project with no assigned work reports an empty queue
  instead of filing a bug (task #12407); the stress sweep names orphans that
  ended themselves (task #12403); the stall watchdog no longer holds the
  footer for a whole interval (task #12401).

## 0.3.24

No wrapper changes. Full notes in
[mcptask-releases v0.3.24](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.24).

**Upgrading takes two commands this time.** `mcptask_runner update --self`
replaces the binary; then a bare `mcptask_runner update` in any one project on
the host, because the helper scripts in `~/.claude/bin` changed and the binary
does not rewrite them on its own. Until that second step runs, a suite started
through `/ci-runner` finds the test lock held by the old `ci_start` and refuses
itself as if another agent held it (task #12369).

Binary changes carried by this version:

- **`harness:` is required in `config/mcptask_runner.yml`.** The runner drives
  a coding CLI named by a profile — `claude`, `codex` or `opencode` — and there
  is no default. `update` writes `harness: claude` once for a project it
  already installed into and says so; a new project needs
  `mcptask_runner init --cli <name>`; a project with neither refuses to start
  and names the key (stories #12276, #12279).
- **Codex CLI and OpenCode are supported harnesses.** `init --cli codex` and
  `init --cli opencode` set a project up for those CLIs; the work loop, the
  card and the mcptask.online protocol are unchanged. Codex login is done once
  by hand (`codex login`); the runner checks it before a run. Both harnesses
  were driven for real on 2026-09-09 (stories #12277, #12278).
- **The runner card shows the harness** beside the model, and `version` opens
  with a `Harness: <name> -> <binary>` line (story #12279).
- **`bin/ci` takes the machine-wide test lock itself** and refuses out loud when
  somebody else holds it (task #12369).
- A failed dashboard dial no longer prints the bearer token into the run log
  (task #12379); a scripted `init` with no terminal skips the prompts instead
  of dying at them (task #12382); the boot banner names the model ids of the
  profile actually in use (task #12381).

## 0.3.23

No wrapper changes. Full notes in
[mcptask-releases v0.3.23](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.23).

**Upgrading is the usual one command** — `mcptask_runner update --self`. The
skills-and-helpers data pack did not change in this version, so a follow-up
bare `update` is not required; the changes below live in the binary itself.

Binary changes carried by this version:

- **`--ignore-quota` now means ignore, everywhere.** The daily mode's
  day-level scheduler used to keep asking mcptask.online about the budget even
  with the flag set, so a REST outage could park an unattended daily host
  until the next business day. With the flag set the runner now performs no
  budget queries at all; the end-of-workday clock still applies — it is a time
  rule, not a quota rule (task #11891).
- **The work window keeps its minutes.** `mcptask_runner init --until 18:30`
  now stores `work_window.end_of_workday_minute` next to the existing hour key
  and the loop stops picking up new work at 18:30, not 18:00. The key is
  additive: a config without it means `:00`, so existing hosts change nothing.
  A value the config cannot hold is refused loudly, never rounded — `--until`
  used to keep only the hour and say nothing (tasks #11892, #11896).
- **`update` protects locally modified helper scripts** the way it has always
  protected skills: content hashes in a manifest, one of five outcomes per
  file (added / up-to-date / updated / conflict-skipped / force-updated), and
  a `.bak` next to anything `FORCE=1` overwrites. On the first `update` after
  this release, a helper edited by hand reports `conflict-skipped` instead of
  being silently overwritten — that is the fix working, not a failure
  (task #11894).
- The Ruby-gem conformance baseline now runs nightly in CI rather than on
  every push, and the docs stopped contradicting each other about its role
  (task #11893). Stale comments aligned (task #11895) and a Windows-only
  test flake pinned down (task #11897).

## 0.3.22

No wrapper changes. Full notes in
[mcptask-releases v0.3.22](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.22).

**Upgrading takes two commands this time, not one.** The usual
`mcptask_runner update --self` replaces the binary, and that is enough for the
loop changes below. It is *not* enough for the skills and helpers: those are a
data pack the binary carries, and they are only written into a project by

```
mcptask_runner update
```

Run it in each host project after updating the binary. Skipping it leaves the
old `/test-runner` and `/ci-runner` in place, and on a project that is not
Rails those name commands it cannot run — which is the very thing this version
fixes. A host that has locally edited a skill keeps its edit; `FORCE=1` takes
the new one and leaves a `.bak`.

Binary changes carried by this version:

- **The bundled CI and test skills stop naming a framework.** `/test-runner`
  and `/ci-runner` used to spell out `bin/rails test`, `test:system` and
  RuboCop, and `check_test_lock` recognised a running suite by six regexes,
  five of which were Ruby. On a Django, Node or Swift host the commands did
  not run and the concurrency guard waved every real test command through —
  blind on exactly the projects a universal runner exists for. Both now read
  what the project declares in `.claude/test-commands.json`, which
  `mcptask_runner init` writes and `update` backfills; when the file is absent
  the toolchain is detected from `go.mod`, `Gemfile`, `package.json`,
  `manage.py`, `pyproject.toml` or `Package.swift`, and when nothing is
  recognised the runner says so instead of guessing a command.

- **Two more places the prompt spoke Rails to everyone.** The auto-squash
  workflow told every project to run `bin/rails assets:precompile
  RAILS_ENV=test` between its unit and system suites, and the manual
  screenshot step named a Rails class. Neither is measured by what it breaks —
  the first costs a turn or invites a plausible substitute, the second is
  silently ignored — but both contradict the claim the product makes.

- **A failed task now waits an hour, not the rest of the day.** A task that
  fails is set aside and the runner moves on; the day no longer ends over one
  piece.

- **The dashboard can take a piece off the skip list.** A piece set aside
  earlier in the day can be released from the card, and the runner picks it up
  again without a restart.

- **A closed socket is described by whoever actually saw it close.** Two paths
  reported a dropped dashboard connection — the read loop, which knows the
  close code the server sent, and a failed write, which knows only that the
  socket was gone. Whichever finished first wrote the notice, so a close with
  a code could be reported as a bare transport error. The reader's account now
  wins, which is what makes "the server closed it, code 1001" trustworthy when
  you are deciding whether to go and look at the server.

## 0.3.21

No wrapper changes. Full notes in
[mcptask-releases v0.3.21](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.21).

**Upgrading:** run `mcptask_runner update --self` on each host. Both changes are
binary behaviour, and the first of them only stops costing you a working day
once the host is actually running the new binary.

Binary changes carried by this version:

- A deploy of mcptask.online now costs one attempt instead of the working day.
  While the site is being deployed the MCP server is unreachable for minutes and
  then comes back by itself. The runner used to spend its entire recovery budget
  inside about forty seconds — a child dies in ten, five seconds between
  restarts, two restarts — so all three attempts lost the same race before the
  server could possibly be back, and the run ended with `error`. That status is
  what ends the day, so one deploy could end a day that had already completed
  eighteen tasks.

  The two situations that reach that path are now told apart where they are
  detected, rather than by reading the message afterwards. A deferred tool that
  never loaded is the child's own miss: it keeps its two fast restarts and still
  ends in an error, because it is not going to fix itself. An outage gets six
  restarts at twelve times the wait — about six minutes, which spans a deploy —
  and when that runs out it ends the way a stall does: a verdict the loop
  carries on from, the task left `in_progress` for the next triage, and no bug
  piece, because a deploy is not a defect anybody can fix. The wait keeps the
  heartbeat going, so a card watched through a deploy says the runner is waiting
  rather than falling silent.

  Like every binary fix, it reaches a host only once that host runs the new
  binary — `mcptask_runner update --self` — and until then a deploy goes on
  costing the day.

- Today's skip list is visible. A task the runner has set aside — out of scope,
  failed, already taken by somebody else, a merge it cannot finish — is skipped
  by every later triage that day, and until now the only trace of that decision
  was one line in the log at the moment it was made. It now shows on the startup
  banner, in every wait, and on the dashboard card, so an operator looking at a
  quiet runner can see what it has already declined rather than wondering why a
  piece keeps not being picked up.

## 0.3.20

No wrapper changes. Full notes in
[mcptask-releases v0.3.20](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.20).

**Upgrading:** run `mcptask_runner update --self` on each host, and do it for
this one rather than at leisure — the fix below can only reach a runner that is
running the new binary, and the situation it fixes keeps happening until then. A
daily process picks the new copy up at its night swap, but only once that copy
is on disk. The project bump alone still changes nothing about what the 08:00
job runs.

Binary changes carried by this version:

- A piece assigned to somebody else while this runner is working it now stops
  the child, instead of being worked to the end by a runner it no longer belongs
  to. The dashboard socket has always carried both halves of an assignment —
  "given to you" cut an idle wait short, and "given to somebody else" reached
  nothing — so a task moved between two agents was picked up by its new owner
  while its old one carried on: two agents on one piece, the same branch name
  pushed twice, two sets of efforts logged. The runner now abandons the piece,
  says so, and goes back to the queue for one that is still its own. It is not a
  reason to stop the day, and the piece is deliberately not set aside: the queue
  has already stopped offering it, and it stays workable if it is handed back.
- The run log is coloured as it is read, and the file itself stays plain. The
  two lines that matter in a wall of uniform text — the ones `Warn` and `Error`
  already mark with a glyph — are painted red and yellow, a child's stderr is
  yellow, and the `[Component]` tags, cost lines and phase separators are dimmed
  so the shape of a run is visible in a scroll. Only what the runner itself
  marked is coloured; guessing a severity from the wording would be wrong on the
  day it mattered. Nothing is written to the file, which is what bug reports
  attach and what people grep. `runner-log --paint` is the same filter over
  stdin, so `tail -f any.log | runner-log --paint` works for a log read some
  other way.

## 0.3.19

**Upgrading:** `bundle update mcptask-rails-runner` in each project for the
wrapper change, and `mcptask_runner update --self` on each host for the binary
ones — the installed copy is per machine, so the project bump alone does not
change what the 08:00 job runs. Both binary changes below are prompt text sent
to the child, so they take effect on the next run the updated binary starts;
there is nothing to migrate.

- The line `Binary.install!` prints just before it hands over with `exec` is
  coloured like everything the binary prints after it: green for a first
  install and for the same version laid down again, yellow for replacing an
  older copy, for keeping a newer one, and for `MCPTASK_RUNNER_BIN` diverting
  the install. Until now it was the last grey line on the screen, sitting in
  front of a coloured wall and looking like the least important thing there
  while being the only line that reports a binary was replaced.

  The palette is a deliberate copy of the binary's own rather than a second
  opinion — `MCPTASK_RUNNER_COLOR` first and winning both ways, then
  `NO_COLOR`, then `TERM=dumb`, then whether the stream is a terminal, and on
  Windows the terminal has to advertise ANSI. Both halves of
  `rake mcptask_runner:update` now answer that question the same way, and a
  redirect or a pipe still gets exactly the bytes it got before.

Binary changes carried by this version:

- Every numbered workflow step that does real work now carries its own "LOG
  PROGRESS NOW" line, and each one names the `TaskUpdate` that closes the same
  step's todo item. A run on 2026-08-25 opened its pull request having logged
  nothing at all, while its plan moved on the dashboard the whole time: three
  anchors sat on the auto-squash spine, the seven steps between them said
  nothing about logging, and the three manual workflows had no anchor anywhere
  — only the block that sits past the last numbered step, which is the
  arrangement already known not to get read. Hanging the log on the call the
  child does make reliably is what ties the effort trail to the plan.
- The child is told to search inside the project directory and never to run
  `find /` or `find ~`. That walk enters macOS's protected folders, and the
  permission dialog it raises names mcptask_runner and blocks the call until it
  times out — at 08:02 there is nobody there to answer it. The instruction
  names where to look instead: `bundle show` / `gem which` for Ruby, `go env
  GOMODCACHE` for Go.

## 0.3.18

No wrapper changes. Full notes in
[mcptask-releases v0.3.18](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.18).

**Upgrading:** run `mcptask_runner update --self` on each host. Both changes
below are binary behaviour, and the first of them is visible in the output of
the very command that installs it — so the run that replaces the binary is
still grey, and every run after it is not.

Binary changes carried by this version:

- The install and update output is coloured, so the one row that needs a look
  no longer reads exactly like the thirty that do not: green for up-to-date
  and added, yellow for updated and force-updated, red for conflict-skipped,
  dimmed section tags, and warnings in red on stderr. It is decided per stream
  and only when the stream is really a terminal, so a pipe, a redirect and a
  launchd log get the bytes they always got; `MCPTASK_RUNNER_COLOR` and
  `NO_COLOR` override.
- A child's process group is remembered when the child starts, so anything it
  leaves behind is still reachable after it exits. A process group outlives
  its leader, but the kernel can no longer name that group once the leader has
  been reaped — and the kill path used to ask at kill time, get nothing, and
  signal a bare pid that no longer resolved. Anything a child started and then
  exited on went on running: a dev server, a backgrounded command, a watcher.
  Nothing raised, so nothing ever reported it. This had shipped in every
  version of the runner there has ever been.

## 0.3.17

No wrapper changes, and no entry was written here at the time. Full notes in
[mcptask-releases v0.3.17](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.17).

Nothing an operator can observe changed in the binary either. The release
carried one refactor — the event stream's assignment callback moved to a
setter so that a caller supplying its own stream gets it too — which leaves
production behaviour identical and exists so the path cannot break silently
under test. Everything else in it was the chaos stress harness, which does not
ship in the binary.

## 0.3.16

No wrapper changes. Full notes in
[mcptask-releases v0.3.16](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.16).

**Upgrading:** run `mcptask_runner update --self` on each host. Everything in
this release is binary behaviour and no new skills or helpers ship with it, so
plain `mcptask_runner update` has nothing to do here. The binary that runs at
08:00 lives in `~/.mcptask/bin` and is replaced by `--self`, never by
`bundle update`.

Binary changes carried by this version:

- The runner card on the dashboard is filled in rather than sparse. It names
  the binary drawing it, says how a finished run went, counts out the retries
  the CLI is riding out, links the pull request a run has just opened, and
  says what an MCP tool call is acting on instead of arriving as a bare tool
  name. A task forked inside a subagent reaches the card too, and the
  notification that ends it is no longer thrown away.
- A card whose stream goes quiet keeps saying the last thing it knew instead
  of emptying out, and the TODO list fills in on Opus and Sonnet as well.
- An idle wait ends the moment mcptask.online says this runner has been given
  a piece, rather than sitting out the rest of the interval.
- A stop on the daily quota says which quota and how many hours it means —
  `worked_today=8.2h of per_day=8h`. The hours are the user's day rather than
  this run's, so a runner that idled all morning could stop on a budget it
  never touched, and the old line gave a reader nothing to tell those apart
  with. The same line now distinguishes a spent budget from an endpoint that
  never answered, and a stop caused by a failed task no longer claims to be a
  quota stop.
- The reconnect notice in the event stream names what closed the socket.

## 0.3.15

No wrapper changes, and no entry was written here at the time. Full notes in
[mcptask-releases v0.3.15](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.15).

## 0.3.14

No wrapper changes. Full notes in
[mcptask-releases v0.3.14](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.14).

**Upgrading:** run `mcptask_runner update --self` on each host. This release
changes loop behaviour inside the binary and ships no new skills or helpers, so
plain `mcptask_runner update` has nothing to do here. The binary that runs at
08:00 lives in `~/.mcptask/bin` and is replaced by `--self`, never by
`bundle update`.

Binary changes carried by this version:

- A queue that has stayed empty for half an hour is now asked about every half
  hour rather than every five minutes. `waiting_strategy.short_wait_minutes`
  remains what the operator configured for the first rounds — it is the right
  answer in the minutes just after a task finishes — and once those short waits
  add up to one `long_wait_minutes`, the long wait takes over until there is
  work again. On the installer's 5 and 30 that is 21 idle rounds across an
  eight-hour afternoon instead of 96, and as many pairs of rows in the
  dashboard's activity feed.
- The quota check made after an empty round no longer ends the day on a silent
  `break` — the log says why the runner stopped. Daily mode's "will wait 1 hour
  before retry" names the wait it actually takes.

## 0.3.13

No wrapper changes. Full notes in
[mcptask-releases v0.3.13](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.13).

**Upgrading:** run `mcptask_runner update` in each project after the binary
upgrade — this release ships a new helper (`runner-log`) and rewritten config
sections, and nothing installs those for you.

Binary changes carried by this version:

- The loop asks `GET /api/:account/pieces/next` before paying for a triage
  session; an empty queue is `no_more_tasks` without a model. Until
  mcptask.online ships the endpoint (task #11691) the 404 falls through to
  triage exactly as before.
- The configured end of workday is the one hard stop, checked after a task
  finishes — and there is no default any more.
- The skip list outlives the process: a restart does not re-pick what today
  already declined. `failure`, `task_already_started`, `merge_failed`,
  `merge_unverified` and `out_of_scope` set the task aside for the day instead
  of stopping.
- `respect_working_hours` is read from the user profile once at startup.
- A guard of the runner's own that did not hold files a bug piece instead of
  a log line.
- `runner-log`, the helper an operator types to tail the current run; the
  install ends with a summary of every config section the runner reads.

## 0.3.12

No wrapper changes. Full notes in
[mcptask-releases v0.3.12](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.12).

**Upgrading:** run `mcptask_runner update` in each project after the binary
upgrade. Nothing does it for you, so without that step the fixes below stay
installed nowhere — the helpers in `~/.claude/bin` and the skills in each
project's `.claude/skills/` keep whatever version they already had. No `--force`
is needed, including on hosts whose skills carry a rewritten model name.

- **The guard against running the test suite directly had stopped guarding.**
  `check_test_lock` refuses a direct `bin/ci` while another agent's suite holds
  the global lock. It looked for pidfiles in a flat directory that nothing has
  written in a long time, so its "pidfile missing and the lock is over ten
  seconds old" check matched every lock there has ever been: each one read as
  stale and the command went through. The guard worked for the first ten seconds
  of a lock's life and never again. The path is now rebuilt from the lock's own
  project, the way the shell helper beside it already did it. A lock that names
  no project is no longer guessed to be dead either — a holder that cannot be
  located is not a holder that can be verified.

- **The refusal now says what to do instead.** Declining to touch a lock owned
  by another working directory was correct for a live one and a dead end for a
  dead one, and a prohibition with nowhere to go is what got the lock bypassed
  in the first place: an agent told not to interfere ran the suite unlocked.
  It now names the way out — a stale lock is reaped by `acquire` itself,
  whatever directory owns it. Ownership also compares normalised paths, so the
  same checkout reached through a symlink, a trailing slash or a subdirectory
  stops looking foreign, while a linked worktree stays correctly distinct.

- **Two failures in taking the lock, both silent.** The directory that
  serialises the moment of acquiring had no staleness handling, so an acquire
  killed midway left it behind for good and wedged every later run behind a lock
  reported as `unknown` — which the orchestrator cannot wait on, so it spun to
  its retry cap and called the lock stuck while naming nothing to delete. And a
  lockfile missing its `PID=` line killed `acquire` outright before the staleness
  check could reap it, leaving a blank error and a malformed lock that every
  retry hit again.

- **Bundled skills no longer declare a `model:`.** A model name written into
  `.claude/skills/` can only be right for one backend, and that directory is
  read by two: the runner's child process and whoever opens the same project in
  a session of their own. Whichever way it was written it was wrong for one of
  them, and wrong silently, because the CLI returns its model error as the
  skill's own result and the agent above reads that as the answer. Each fork now
  runs on its session's own model; `context: fork` is untouched, and that is
  what actually keeps a fork's output out of the parent's context.

- **A SIGTERM is not a failed attempt, so the runner announces no retry.**

## 0.3.11

No wrapper changes. Full notes in
[mcptask-releases v0.3.11](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.11).

- **A role that ignores working hours is no longer stopped by its hour goal.**
  A runner configured to work until 23:00 was being killed mid-task at 18:15,
  and the setting everyone reached for was the wrong one: `end_of_workday_hour`
  only governs how long an idle loop waits for a new task, and never touches a
  task already running. What ended the day was the daily hour quota, which reads
  `today.hour_goal` from mcptask.online and stops once the hours worked reach
  it. The `respect_working_hours` flag on the user's role reads like the switch
  that turns this off, and it never was — it decides where a logged effort lands
  on the timeline, nothing more. The quota guard now reads the flag from
  `time_status` and, when the role has opted out, neither the spent budget nor a
  zero-budget weekend stops the loop. A poll that does not answer still fails
  closed: no answer from the endpoint is not permission to run. Nothing changes
  until the server ships the field, because an absent flag keeps its old
  meaning.

- **A disabled fetch tool is a detour, not the end of the day.** Triage treated
  an unavailable piece-fetch tool as a terminal condition and ended the run,
  which turned one missing MCP tool into a whole idle day.

## 0.3.10

No wrapper changes. Full notes in
[mcptask-releases v0.3.10](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.10).

- **The bundled helpers find Ruby on a machine that does not use rvm.** A Mac
  mini managing Ruby with rbenv got the system 2.6 for every test and CI run, and
  the binstubs died before printing anything worth reading. The helper was written
  where rvm was: it looked for `.ruby-version` in the current directory only,
  probed three fixed paths under the home directory, and matched on what those
  directories were named. None of that covers the case rbenv actually fails on —
  the shell these helpers run in is neither interactive nor a login shell, and
  rbenv, asdf and mise all install themselves from a line in `~/.zshrc` that such
  a shell never reads. They now ask each manager where it keeps the pinned
  version, fall back to its documented layout when the manager itself is
  unreachable, cover rvm, rbenv, asdf, mise, chruby, frum and Homebrew alike, and
  confirm each candidate by asking that interpreter its version rather than
  trusting a directory name. Which interpreter a run got is recorded in its log
  header, and a pinned version the machine does not have says so instead of
  failing later somewhere else.

- **The shipped permission baseline no longer names one developer's home
  directory.** It granted read access to `/Users/josefchmel/.rvm` literally,
  which on anybody else's machine grants nothing. The paths are relative to the
  home directory now, and the other version managers are in the list.

## 0.3.9

No wrapper changes. Full notes in
[mcptask-releases v0.3.9](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.9).

- **A ticket the runner declines as too large no longer ends the working day.**
  Reading a bug report and concluding that it is a multi-day feature is a fair
  judgement to reach, but the only word the runner had for it was "failure" — and
  "failure" stops the loop. One such call, made 96 seconds into a run, exited the
  process at 10:17 with seven hours of the day left: exit code zero, a clean run
  in the scheduler's record, and nothing anywhere to say a day had been given up
  over one oversized ticket. The judgement now has an outcome of its own. The
  agent writes its scope assessment on the piece, logs the analysis as the work it
  was, blocks the ticket so triage stops offering it, and the loop moves to the
  next task. A second refusal of the same ticket does still stop the loop —
  that means the block did not take — and it says so rather than exiting quietly.

- **A task belonging to a different project is discarded instead of worked.** The
  runner never checked that the piece triage picked came from the project named in
  CLAUDE.md. Upstream, one runner's answer was reaching every connected client, so
  a runner installed for one project picked up another project's task and set
  about it. Triage now reports which project the piece it fetched belongs to, and
  a mismatch is thrown away.

- **One launcher log file per run, instead of one that grows forever.** Nothing
  ever truncated the per-project log: 401 MB across projects on one machine, 277 MB
  of it in a single file, and diagnosing a run meant locating its start marker
  inside all of that. Each run gets its own file now, pruned at 30 days or 500 MB
  per project, whichever bites first. Existing installs keep appending to their old
  file until install is re-run, and that file is left alone rather than deleted —
  the disk space is the operator's to reclaim.

- **The installer says which account a scheduled job will authenticate as.** On a
  host carrying more than one mcptask account, regenerating a job could silently
  swap its identity: nothing failed, nothing was logged as wrong, and the work
  landed on the wrong dashboard until somebody decoded the token by hand.

- **The bundled skills follow the mcptask parameter renames.** The MCP tools are
  moving to names that state which id form each parameter carries. The skills ship
  the new names now with the old ones kept as a transitional note, so a host that
  updates before the server change still matches whichever names its own server
  currently expects.

## 0.3.8

No wrapper changes. Full notes in
[mcptask-releases v0.3.8](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.8).

- **A run that merged its PR no longer reports none of the work it did.** The
  auto-squash prompt stated its progress-logging cadence in a block after the
  last numbered step; an agent working that fourteen-step spine for half an hour
  never came back to it. One task ran 36 minutes, completed every step, merged,
  and logged nothing — the effort only reached the dashboard because a later pass
  re-picked the task. Each milestone is now named at the step where it falls due,
  the CI-failed path gets a logging point it never had, and a resumed session
  keeps the cadence instead of losing it with the rest of the workflow.

- **The end of the working day is a setting rather than a constant.** The runner
  stopped at 18:00 no matter what; the installer now asks, and `--until` sets it
  per run.

## 0.3.7

No wrapper changes. Full notes in
[mcptask-releases v0.3.7](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.7).

- **0.3.6 only ever reached one platform — 0.3.7 is that release, delivered.**
  rubygems.org was in the middle of an outage while 0.3.6 was being pushed. The
  six platform gems go up one at a time; `aarch64-linux` landed and the next push
  got a 503, which took the rest of the release down with it. Re-running did not
  help either: rubygems refuses to repush a version that already exists, so the
  job died on the gem it had sent and never reached the five it had not. Every
  platform gets 0.3.7; on `aarch64-linux`, 0.3.6 already carries the same binary.

  The release job now asks rubygems which gems it already has and skips those, so
  a release interrupted half way can be finished by running it again.

## 0.3.6

No wrapper changes. Full notes in
[mcptask-releases v0.3.6](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.6).

- **The scheduled job stops running a binary its project has already replaced.**
  `rake mcptask_runner:*` has always installed the gem's bundled binary over
  `~/.mcptask/bin/mcptask_runner` when it was newer; the launchd/systemd job was
  the one path that skipped it, because the generated launcher execs that
  installed copy directly. An unattended host would pull main, run
  `bundle install` while working a task, never call `mcptask_runner:update`, and
  sit on a stale runner indefinitely. A scheduled run now reads the project's own
  `Gemfile.lock`, and if it names a newer wrapper than the running binary, it
  installs that gem's copy and re-runs on it.

  This is not a download. The runner still never fetches a release on its own —
  it only honours the version already merged and installed on purpose. Set
  `MCPTASK_NO_ADOPT=1` to keep a host's binary pinned regardless.

  Note the ordering: the already-installed binary is the one that decides whether
  to adopt, so a host starts keeping itself current only once it is running 0.3.6
  or later. Hosts on 0.3.5 and older need one `rake mcptask_runner:update` by hand
  first.

## 0.3.5

No wrapper changes — this release carries a new binary. Full notes in
[mcptask-releases v0.3.5](https://github.com/jchsoft/mcptask-releases/releases/tag/v0.3.5);
what a host running the scheduled job will notice:

- **A run that overflows its context now reports what it produced.** A task
  whose pull request was already open was being called `error` with "task
  exceeds token limit". That filed a bug piece for work that had shipped, and
  because the quota decider stops a day on any error, one nearly-finished task
  ended the rest of the day's runs. It now reports `overflow_pr_open`, the task
  stays in progress, and the loop carries on to the next one.
- **The session that replaces an overflowed one is told how to survive.** The
  in-process restart used to get one sentence of encouragement while the
  cross-process handoff carried the whole context budget; both now get the same
  rules, plus a measured account of where the previous session's window went —
  which file it re-read ten times, which edit kept missing.
- **The runner now logs what each attempt cost.** One `[context_cost]` line per
  attempt: tool calls, tool output in kB, files read whole, ranged reads, failed
  edits. Diagnosing the run that prompted all of the above meant grepping 1.3 MB
  of stream by hand.
- **Hosts pinned to a non-Claude model get their dashboard todo list back.** On
  third-party models behind a local proxy the child never called `TodoWrite`, so
  the card rendered empty; the instruction is now explicit for those hosts and
  stays out of the way for Claude's own models, which do it natively.

## 0.3.4

The install stops taking things away from the host it is setting up. All three
of these were in every release up to and including 0.3.3.

- **A project's own token variable survives.** `init` replaced the whole
  `mcptask-online` entry in `.mcp.json` with one hardcoding
  `Bearer ${MCPTASK_TOKEN}` — on every install, not only `--force`. A project
  naming its own variable, and so its own mcptask.online account, was quietly
  moved onto whatever account `MCPTASK_TOKEN` happened to hold. That does not
  fail: it succeeds as the wrong user, and every task, effort and bug lands on
  somebody else's dashboard, with the scheduled job carrying that token to 08:00.
- **A token living inside `.mcp.json` is no longer deleted.** The legacy gem's
  installer wrote tokens into an `env` block on the entry, which makes it the
  shape a migrating host arrives in. Replacing the entry removed the only copy —
  nothing else had it, because a token that already resolves is deliberately left
  alone — and the job then got `SET_MCPTASK_TOKEN_HERE` with nothing left to
  re-resolve, so re-running could not repair it. Such an entry is now left exactly
  as it is, and the install says so.
- **An unparseable `.mcp.json` is refused, not replaced.** It used to be treated
  as absent, which deleted every other MCP server configured in it. One trailing
  comma was enough, and a project that already runs a coding CLI with servers of
  its own is the normal case. The install now names the file and the parse error;
  `--force` moves it aside to `.mcp.json.bak` and writes a fresh one.

## 0.3.3

- The bundled skills now ask for the model the host actually has. Eight of them
  — `ci-start`, `ci-wait`, `test-start`, `test-wait`, `wait-unlock`, `discover`,
  `memory-search`, `mcptask-read` — ship declaring `model: haiku`, and on a
  project whose `models:` are pinned away from Anthropic that alias is not
  redirected by `ANTHROPIC_DEFAULT_HAIKU_MODEL`: the coding CLI resolves a
  skill's own `model:` against its built-in table, asks for
  `claude-haiku-4-5-20251001`, and gets a 404. The skill then hands the error
  text back **as its result**, which the agent above reads as the skill's answer
  and works on regardless. One host had been running that way for as long as its
  models had been pinned — no CI started, no tests run, nothing discovered — with
  every run reporting success. `install` and `update` now rewrite that line to
  the pinned `primitive`, and say which model the forks will use.
- The scheduled job's time is asked for instead of being 08:00 and unspoken.
  `--at HH:MM` or `MCPTASK_RUN_AT` answers it without a terminal; a value that is
  not a time of day is refused rather than rounded down to the default. The time
  is printed either way — it used to live in the generated file and nowhere else.
- The install says how to run the job once by hand, so the first evidence that a
  host works does not have to arrive the next weekday morning.
- On macOS a re-install boots the old job out by service target
  (`gui/$(id -u)/<label>`) rather than by plist path. The path form answers
  `Boot-out failed: 5: Input/output error` where the target form answers
  `3: No such process`, and only one of those can be acted on.

## 0.3.2

- A token `mcptask_runner:install` provisions now reaches the scheduled job it
  generates in the same run. It did not: the token was written to a shell export
  file that only the next login shell reads — and launchd reads none — so the job
  got `SET_MCPTASK_TOKEN_HERE` and refused to start at 08:00, even after
  re-running with `FORCE=1`. That took two installs and a new terminal in
  between, and nothing said so.
- A job written with a placeholder now says it **will not start**, and names both
  ways to fix it. The old wording read as a note and went unnoticed.
- Re-installing prints how to *reload* the job rather than how to activate it:
  launchd and systemd hold their own copy of a loaded job, so rewriting the file
  changes nothing — including the token — until it is reloaded.
- The install says where the run log is and how to follow it, how to stop a run
  that is going on, and how to switch the job off. On Windows the activation
  command gained `/F`, without which a re-install printed a command that fails.

## 0.3.1

- `mcptask_runner:install` no longer asks for mcptask.online credentials on a
  host whose token already resolves — from `.mcp.json` or the environment. It
  says which one it found and where, and leaves it alone; set `MCPTASK_EMAIL`
  and `MCPTASK_PASSWORD` to replace it deliberately. Where there really is no
  token, the step now says whose account it wants, that the password is
  exchanged once and never stored, which file the token lands in, and that the
  runner will not start without one.
- The release workflow waits for the Go binaries instead of failing when the two
  tags are pushed minutes apart.

## 0.3.0

- The Go runner is the runner: this gem is the Rails distribution, and the
  legacy `mcptask_runner` gem is retired to critical fixes and its role as the
  conformance suite's reference implementation.

- The ARM Linux platform gem is named `aarch64-linux`, which is the platform
  such hosts actually resolve. 0.2.4 published it as `arm64-linux`, which
  matches nothing: every Graviton server, ARM CI runner and Docker container on
  Apple Silicon fell back to the binary-less `ruby` gem and failed at run time.
  That gem stays published and unreachable.
- `mcptask_runner:install` and `:update` copy the binary out of the gem to
  `~/.mcptask/bin/mcptask_runner` and run it from there, so the scheduled job
  they generate survives the next `bundle update` — which deletes the gem
  directory the job used to point into. They print which version they wrote and
  never replace a newer installed binary with an older one. Migrating hosts
  should re-run install once, with `FORCE=1`, to regenerate the job.

## 0.2.4

- First release. Thin Rails wrapper around the `mcptask_runner` Go binary,
  with the rake surface of the legacy `mcptask_runner` gem kept unchanged so
  migrating is a one-line Gemfile edit.
- Platform gems for `arm64-darwin`, `x86_64-darwin`, `arm64-linux`,
  `x86_64-linux` and `x64-mingw-ucrt`; the `ruby` fallback gem explains how to
  supply a binary through `MCPTASK_RUNNER_BIN`.
