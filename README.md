# Flowboard — Personal Kanban Board

A simple three-stage Kanban board for organising personal work.

## Run
1. Extract the ZIP archive.
2. Open `index.html` in a modern browser.
3. Add tasks and move them between To-do, Doing, and Done.

No installation, backend, account, or API key is required.

## Features
- Three columns: To-do, Doing, and Done
- Add tasks with title, optional description, and priority
- Drag and drop cards between columns on desktop browsers
- Edit and delete tasks
- Move buttons as an alternative to drag and drop (useful on touch screens)
- Search tasks by title or description
- Sort by recently added, oldest first, or priority
- Task counts and overall completion percentage
- Automatic saving in browser localStorage

## Data
Tasks are stored in the current browser profile on this device. There is no cloud sync or online backup. Clearing browser site data may remove saved tasks.

## Structure
```text
Personal_Kanban_Board/
├── index.html
├── README.md
└── static/
    ├── app.js
    └── style.css
```
