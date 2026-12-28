# task-manager-app

A simple to-do list that runs in the browser. Built with HTML, CSS and JavaScript.

![The task list with one completed task and two still to do](screenshot.png)

## Features

- Add, edit and delete tasks
- Tick tasks off when they are done
- Filter by all, active or completed
- See how many tasks are left
- Tasks are saved in local storage, so they are still there when you come back

## Run it

Download the project and open `index.html` in a browser. There is nothing to install.

While editing a task, press Enter to save or Escape to cancel.

## How it works

All tasks are kept in one list in `script.js`. Every change updates that list, saves it to local storage and draws the page again from it, so what you see always matches what is saved.

| File | Contents |
| --- | --- |
| `index.html` | Page structure |
| `style.css` | Appearance |
| `script.js` | Adding, editing, filtering and saving tasks |

## Ideas for later

- Due dates
- Drag tasks to reorder them
