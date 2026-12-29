# Case study: the migration that passed its tests and failed for users

Quillpoint 1.1.0 couldn't open task lists saved by earlier versions. Worse, pressing **Try Again** made the app start empty. No data was lost, but it looked lost. Version 1.1.1 fixed both problems on the same day, July 5, 2026.

## What was changing

Until 1.1.0, a task's project was optional in the database (`Project?`). That had already caused a bug, so 1.1.0 made it required. Existing data had to be converted: any task without a project needed one.

SwiftData does this with a migration plan. You describe the old shape of the data (`SchemaV1`), the new shape (`SchemaV2`), and the step between them. Tasks without a project get their parent's project, or else the first project in the list.

## What went wrong

There were two separate bugs.

**1. The description of the old data was slightly wrong.** `SchemaV1` spelled out the link from a task back to its project. The models that had shipped in 1.0.x left SwiftData to infer that link. The difference looks harmless, but SwiftData compares the description with the file. It decided that real 1.0.x files weren't version 1, and refused to open them (`loadIssueModelContainer`).

**2. The safety net hid the data.** When a file didn't open, 1.1.0 moved it to a Quarantine folder. The idea was to protect it. But **Try Again** then found no file, created an empty one, and showed an empty app. The user's tasks were safe in a folder that the app never mentioned.

## Why the tests didn't catch it

The migration tests created a version 1 database using `SchemaV1`, then migrated it. Both sides contained the same mistake, so they agreed with each other. The tests proved that the plan could migrate its own idea of an old file, not a real one.

## The fix

- `SchemaV1` now matches the models that shipped, including the inferred link.
- A file that doesn't open **stays where it is**. Try Again tries the same file again, so it works as soon as a fixed version is installed.
- Setting the data aside is now a separate action, **Start Fresh**, which asks first and never deletes anything.

## How it was checked

The test suite now includes [a database written by the real 1.0.x app](../TaskTrackerTests/Fixtures/v1_0_x.store), with 3 projects and 25 tasks of sample data. [A test](../TaskTrackerTests/MigrationTests.swift) opens a copy of it through the migration plan.

To make sure the test was worth having, the old mistake was put back: the test failed with the same error users saw. With the fix, it passes. Another test checks that a file that doesn't open is left in place.

## What came after

Work on recovery continued in the next versions:

- **1.1.2** can restore from a backup, a set-aside file or a JSON export, all from the recovery screen. It also refuses to open data written by a newer version, so an older app can't damage it.
- **1.1.3** fixed a flaw in that new restore. It moved the current file away *before* copying the backup, so a failed copy left no file at all. It now makes the copy first.

## Lessons

- **Test a migration with a file the old version really wrote.** A file made by today's code only shows that today's code agrees with itself.
- **When something fails, leave the data alone.** Moving it "to be safe" was what made it look lost.
- **Check that a regression test fails without the fix.**

The design of the migration system is described in [migration-architecture.md](migration-architecture.md).
