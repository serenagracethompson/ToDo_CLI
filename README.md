# ToDo CLI: Due Dates & Overdue View (Phase 1 Plan)

> Forked from [dudejaabhinav/ToDo_CLI](https://github.com/dudejaabhinav/ToDo_CLI). All original code is by the original author. This README documents the current project and my plan for extending it.

## Project Overview

ToDo CLI is a command-line task manager written in Java (Maven). Tasks are stored as JSON in `~/.todo-cli/todo_list.json`. Users can add, list, update, delete, and change the status of tasks (`to-do`, `in-progress`, `done`).

## How to Run

Requires Java 17+ and Maven.

Build the project (this creates a runnable jar with the `org.json` library bundled in):

```
mvn clean package
```

Run a command:

```
java -jar target/ToDo_CLI-1.0-SNAPSHOT.jar <command> [arguments]
```

### Current commands

```
java -jar target/ToDo_CLI-1.0-SNAPSHOT.jar help
java -jar target/ToDo_CLI-1.0-SNAPSHOT.jar add Buy milk
java -jar target/ToDo_CLI-1.0-SNAPSHOT.jar list
java -jar target/ToDo_CLI-1.0-SNAPSHOT.jar list in-progress
java -jar target/ToDo_CLI-1.0-SNAPSHOT.jar update 1 "Buy oat milk"
java -jar target/ToDo_CLI-1.0-SNAPSHOT.jar status-update 1 done
java -jar target/ToDo_CLI-1.0-SNAPSHOT.jar delete 1
```

## Current Structure

| Class | Purpose |
|---|---|
| `ToDo` | Entry point (`main`); passes arguments to `CommandParser` |
| `CommandParser` | Splits the command name from its arguments and selects the matching command |
| `Command` (interface) | Defines `run(String[])` and `help()`; each command implements it |
| `AddCommand` | Adds a new task |
| `ListCommand` | Lists all tasks, or tasks with a given status |
| `UpdateCommand` | Changes a task's description |
| `StatusUpdateCommand` | Changes a task's status |
| `DeleteCommand` | Deletes a task by id |
| `HelpCommand` | Prints the list of commands |
| `Constants` | Command names, status values, and the JSON file path |
| `Task` | Model class (id, description, status, timestamps). Currently unused by the commands, which work directly with `JSONObject` |

## Planned Feature: Due Dates and Overdue View

**What:** Let users give each task an optional due date, see due dates in the task list, and filter for overdue tasks.

**Why:** The app tracks status but not time. Due dates make it a more useful planner, and an overdue view shows what needs attention first.

### Planned CLI usage

```
add Buy milk --due 2026-12-20     # add a task with a due date
due 3 2026-12-25                  # set or change the due date of task 3
due 3 none                        # remove the due date
list overdue                      # show tasks past their due date and not done
list                              # now shows a Due column
```

### Implementation Plan

**New files**
- `DueCommand.java`: implements `Command`; validates the date and updates the task's `dueDate` and `updatedAt`.

**Modified files**
- `Constants.java`: add `DUE_COMMAND_NAME = "due"` and an `OVERDUE_FILTER = "overdue"` constant.
- `CommandParser.java`: register `DueCommand`.
- `AddCommand.java`: detect an optional `--due <date>` flag, remove it from the description text, and save `dueDate`.
- `ListCommand.java`: add a Due column and accept `overdue` as a filter alongside the status filters.
- `HelpCommand.java`: document the new command and options.

**Data change**

Each task may get an optional field, stored as an ISO date string:

```json
{ "id": 1, "description": "Buy milk", "status": "to-do", "dueDate": "2026-12-20" }
```

**Key logic**
- Parse dates with `java.time.LocalDate.parse()` (format `YYYY-MM-DD`).
- A task is overdue if `dueDate < today` AND `status != done`.
- Tasks with no due date show `-` in the Due column and are never overdue.

### Edge Cases and Assumptions

- An invalid date format (e.g. `12/20/2026`) shows an error and the task is not saved.
- Past dates are allowed on `add` and `due` (they will immediately show as overdue).
- Existing tasks without a `dueDate` must keep working (use `optString` instead of `getString`).
- `--due` without a date, or a nonexistent task id, shows the usage message.
- Dates are compared using the system's local date.

### Challenges

- Parsing the `--due` flag out of `add`, since `AddCommand` currently joins all arguments into the description.
- Keeping `list` output aligned once a new column is added.
- Every command repeats the same read/parse/write JSON code, so a change touches many files.

### Testing Plan

- Add tasks with and without due dates.
- Set, change, and clear a due date with `due`.
- Check that `list overdue` shows only past-due tasks that are not done.
- Mark an overdue task `done` and confirm it disappears from the overdue list.
- Try invalid dates and invalid task ids.