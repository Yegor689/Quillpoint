<p align="center">
  <img src="assets/logo.png" alt="Quillpoint" width="160">
</p>

<h1 align="center">Quillpoint</h1>

<p align="center"><strong>A calm, keyboard-first task manager for macOS.</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-macOS-lightgrey" alt="Platform">
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="License">
  <a href="https://github.com/Yegor689/Quillpoint/actions/workflows/tests.yml"><img src="https://github.com/Yegor689/Quillpoint/actions/workflows/tests.yml/badge.svg" alt="Tests"></a>
</p>

Quillpoint keeps your work in plain, nestable lists you can fly through without
ever reaching for the mouse — type a task, hit Return for the next, Tab to nest
it under the last. It's a native SwiftUI app: fast, quiet, and built to stay out
of your way. And because losing a to-do list is its own small disaster, every
restore snapshots your current data first, so nothing you do is one click from
gone.

![Quillpoint showing the All Projects view grouped by priority](assets/screenshot-v2.png)

## Why Quillpoint

- **Write, don't fill out forms.** Tasks are rich text — **bold**, *italic*, and
  links right in the title or notes. Paste from anywhere; formatting comes along.
- **Structure that bends to you.** Drag to reorder, drop one task onto another to
  nest it, drag a subtask out to promote it. Completed work quietly sinks to the
  bottom so the top of your list is always what's next.
- **Fingers on the keys.** Arrow keys, Return, and Tab/Shift+Tab move, create,
  and nest tasks without a single click. ⌘N for a new item, ⌘, for settings.
- **Two ways to look at it.** A focused, per-project list when you're heads-down,
  or an All Projects view grouped by project or priority when you're planning.
- **See what you got done.** A Report view lays out what you completed, day by
  day, over any date range you pick.
- **Reminders that reach you.** Attach a date to any task, pick a preset, and get
  a native notification with Mark Done and Snooze — plus an optional Upcoming
  view that lists every reminder by when it's due.
- **Yours to keep.** Full undo/redo, scheduled backups you can name and pin, and
  JSON export/import. Updates migrate your data safely — and if it ever won't
  open, a recovery screen restores it from a backup or JSON without touching
  what's there.

## Install

Download the latest version from [Releases](https://github.com/Yegor689/Quillpoint/releases/latest)
and move **Quillpoint.app** to your Applications folder. It needs macOS 26 or
later on Apple Silicon. The app isn't notarized by Apple, so macOS warns on the
first launch; the release notes explain how to open it.

**Don't use versions 1.1.0 to 1.3.2 on macOS 15.** They open there, but can crash
when you delete a task or project, restore a backup, or import data that replaces
what's there: SwiftData on macOS 15 stops the app when a task loses its required
project. Versions after 1.3.2 need macOS 26.

## Build it yourself

You need Xcode 26 or later.

```bash
git clone https://github.com/Yegor689/Quillpoint.git
```

Open `TaskTracker.xcodeproj` in Xcode and run (⌘R). No dependencies, no setup —
pure SwiftUI and SwiftData.

## Engineering highlights

- **Data model.** Projects, tasks and one level of subtasks, with every task
  required to belong to a project. See [docs/MODEL.md](docs/MODEL.md).
- **Migrations that leave your data alone.** Older stores are backed up, then
  upgraded through a versioned schema. A store that won't open stays where it is.
- **Consistent backups.** SQLite's `VACUUM INTO` copies the live store in one
  transaction. A restore first saves the current data, and stops if it can't.
- **Tests from real failures.** The suite includes a store written by the real
  1.0.x app, because a store made by the current code missed a migration bug.
  [The case study](docs/case-study-migration.md) tells how.

## Architecture

The app is a SwiftUI `NavigationSplitView` over a SwiftData store. UI lives in
`Views/`, with `@Observable` stores (`TaskStore`, `ProjectStore`,
`BackupManager`, `ReminderManager`, `AppSettings`) handling mutations and side
effects. Backups snapshot the live store with SQLite's `VACUUM INTO` for a
consistent, self-contained copy (no `-wal`/`-shm` sidecars), and restore happens
in place so the window updates live. See
[docs/MODEL.md](docs/MODEL.md) for the data model and a view/manager breakdown.

## Tests

In Xcode, press ⌘U. The tests also run in GitHub Actions, on macOS 26, on
every push to `main`.

The tests run inside the app, which opens your Quillpoint data when it starts. If
you use Quillpoint on the same Mac, make a backup first.

## How it was made

Quillpoint is Yegor's project, developed with Claude Code as an AI coding
assistant. The commits it helped write name it as co-author.

## License

[MIT](LICENSE)
