# Dovetail on Windows

[Back to the guide](README.md)

The window is your week. Events come from your calendars; task blocks are placed by Dovetail in the time that is left.
Dovetail keeps running in the tray when you close the window.

## Add or find anything

Press **`Alt+Space`** from any app (or `Space n` in the calendar, or the magnifier button). One field adds, finds and
starts things:

| You type | What happens |
| --- | --- |
| `Report 45m p1 by Friday` | A task: 45 minutes, top priority, due Friday. Added on Enter. |
| `Coffee with Sam 2pm Monday` | An event, opened in the editor so you can pick its calendar. |
| `report` | Finds tasks and events to come with that word. |
| `settings`, `today`, ... | Runs a command. |

## The week

- **Click** a task block or an event to edit it. The editor opens beside the calendar, which stays in use.
- **Drag** a task block to pin it where you want it. Dovetail plans everything else around a pinned block.
- **Right-click** a task block for complete, do later, done and unpin.
- **Double-click** empty space to add an event there.
- A block marked ▶ is under way.
- The color key under the calendar says which calendar each color is. Settings can hide it.

## The Now strip

Above the calendar is the block under way and the time it has left, or what comes next.

When nothing is under way:

- **Start** begins the next block now, at its whole length, even if it was planned for later.
- **Do later** holds the whole task back: an hour, three hours, this evening, tomorrow, next Monday, or a time you pick.
- **Join** opens the video call of a meeting that is about to start.

While a block is under way:

- **Finish block** says this block is done. The task's other blocks stay as planned.
- **+15 min** gives the block more time.
- **Stop...** asks how it ends: done for now (the time worked is kept and the rest is planned again), this block is
  done, or the whole task is complete.

Forgetting to press Start costs nothing. Completing a task that was never started counts the block it was planned in.

## Tasks

A task has a title and a duration. Everything else is optional:

- **Smallest chunk**: Dovetail may split a long task, but never into pieces smaller than this.
- **Priority**: 1 is highest. It decides who gets the time when there is not enough.
- **Deadline**, and whether it is **hard**. A hard deadline that cannot be met raises a warning.
- **Not before**: do not plan it earlier than this.
- **Schedule**: which hours it may go in ("Work", "Personal", ...).
- **Location**: only planned on days you are there.
- **Travel before / after**: time kept clear around each block.
- **Blocked by**: tasks that must be finished first.
- **Repeat**: a recurring task. "Skip if missed" drops an instance you did not get to, instead of carrying it over.

## Events and invitations

A new event is a real event on the calendar you choose, so invitations come from that address. You can add guests, a
video call (Meet or Teams, whichever the calendar has), a place and travel time. Events you were invited to can be
answered from Dovetail, and **`Alt+J`** joins the meeting that is on now or about to start, from any app.

## Settings

Open with the person button or `Space a`.

- **Account and calendars**: connect accounts, choose which calendars to import and their colors, and optionally show
  your busy time on your other calendars.
- **Scheduling**: timezone, grid size, and how tasks are planned: by their estimates, or from how such tasks have
  actually gone.
- **Schedules**: the hours tasks may be placed in.
- **Locations**: where you are on which weekdays, and days away.
- **Keyboard shortcuts**: every shortcut can be changed. See [shortcuts](shortcuts.md).
- **Server**: start Dovetail when you sign in to Windows.

## The tray

Right-click the Dovetail icon in the tray to open Dovetail, its settings or the keyboard shortcuts, or to quit. When an update is ready, "Restart
to update" appears there; otherwise it installs the next time Dovetail quits.
