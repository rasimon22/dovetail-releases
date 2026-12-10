# How Dovetail plans

[Back to the guide](README.md)

Every time something changes (a new task, a moved meeting, a block that ran over) Dovetail plans all your open tasks
again. You never have to tidy the plan yourself. These are the rules it follows.

## What it aims for

1. Miss as few deadlines as possible, weighing higher-priority tasks more.
2. Then finish everything as early as it can.

Late work is still planned, and flagged. A hard deadline that cannot be met raises a warning.

## Where tasks can go

- Only in the hours of the task's **schedule**, and never on top of an event that blocks time.
- A long task is split into chunks, none smaller than its **smallest chunk**.
- **Travel time** before and after is kept clear, around events and around every chunk of a task.
- A task with a **location** is only placed on days you are there.
- A task that is **blocked by** another comes after it.

## What stays put

- A block you **pinned** by dragging it.
- A block starting in the **next two hours**, so the plan does not shift under you. It still moves if an event lands
  on it.
- A block that is **under way**. It stays where it is whatever else changes, and runs on to now if you go over.

## Starting, stopping and putting off

- A block begins when you start it, not when it was planned. Started late, it comes to now at its whole length.
- Stopping records the time you actually worked. What is left of the task is planned again.
- Only one block is under way at a time.
- **Do later** holds the whole task back until the time you choose, pinned or not.
- Forgetting to start costs nothing: completing a task counts the block it was planned in.

## Recurring tasks

A missed instance is carried over until it is done. A task marked **Skip if missed** is not: once the hours it could
still be done in are over, that instance is dropped.

## Invitations

An invitation you have not answered blocks time only if you turn that on in Settings → Scheduling.

## Planning from history

Settings → Scheduling → **Plan tasks** chooses between two planners:

- **By their estimates** (the default) trusts the durations you give.
- **From how they have gone** learns from your history: it allows more time for the kind of task that tends to run
  over, avoids hours you tend to run late in, and aims a task earlier when it would finish too close to its deadline.
  A task it cannot find that room for is marked **at risk**. With no history yet, it plans exactly as the first does.
