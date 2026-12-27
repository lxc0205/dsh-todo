# Work Schedule (dsh-todo)

A left-sidebar weekly task planner for DeepSeek Harness (DSH).

## Features

- Left-sidebar entry opens a Monday-first weekly panel with previous / current / next week navigation.
- Add, edit (pencil button), check off, and delete tasks per day; past days allow deleting existing tasks only.
- When the date changes, unfinished tasks from earlier days move to the current day and are removed from their original day.
- Each day column shows `completed / open / total` counts with a color legend.
- Horizontal mouse-wheel scrolling across the week, deferring to vertical scrolling inside a day's task list.
- Bottom "Open JSON" button reveals `tasks.json` in the local file manager (set `TASKS_JSON_PATH` in `client.js` to an absolute path).
- Chinese and English UI, adapting to DSH's light and dark themes.

## Install

Install from the DSH plugin market (Discover) or directly from GitHub:

```
dsh plugin add lxc0205-dsh-todo
dsh plugin add lxc0205/dsh-todo
```

Or install a local checkout via `plugin_manager` with `install_bundle`, then refresh the Web GUI and open "Work Schedule" in the left sidebar.

## Data

Tasks are stored in the browser's `localStorage` under `dsh.weekly-planner.tasks.v2`. The bundled `tasks.json` is an empty template snapshot (`[]`), not personal task data.

## License

MIT
