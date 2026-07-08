# kanban_app

# Kanban Board

A single-file, dark-themed kanban board with drag-and-drop task management.

## Features

- **Three-column layout**: To-Do, Ongoing, Complete
- **Drag-and-drop**: Move tasks between columns
- **Inline editing**: Click any task to edit its title
- **Delete confirmation**: Modal confirmation before removing tasks
- **Task counters**: Count per column updates live
- **Glassmorphic UI**: Dark background, frosted glass panels, smooth transitions

## How to Use

1. Type a task title and press Enter or click "Add task"
2. Drag tasks between columns to change status
3. Click a task title to edit it; press Enter to save or Escape to cancel
4. Click the ✕ button on any task to delete it (requires confirmation)

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| Enter (in input) | Add new task |
| Enter (while editing) | Save task edit |
| Escape (while editing) | Cancel edit |

## Architecture

- **No dependencies**: Vanilla JavaScript + Tailwind CDN
- **Storage**: Currently expects `/api/tasks` endpoint (GET/POST). Will fail without a backend. If this is meant to be standalone, swap to `localStorage`.
- **Drag API**: Native HTML5 drag-and-drop, no library
- **XSS protection**: HTML-escaped task titles
- **Responsive**: Mobile (1 col) → Desktop (3 cols)

## Known Issues

- **API dependency**: Code hardcodes fetch to `/api/tasks`. If you want this to work offline, replace `saveTasks()` and `loadTasks()` with localStorage calls.
- **Dead code**: Lines with `capitalizedTitle` are commented out and unused; remove them.

## Performance

No issues at typical task volumes (<500 tasks). localStorage has ~5MB limit; API removes that constraint.

---

**Missing something? Clarify:** Is this meant to work without a backend (use localStorage), or do you have an API running?
