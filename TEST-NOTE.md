# Test & Submission Note (TASK-FSD-02)

## Test Cases (Dummy Data)
1. **Ordinary Case (Add, Persist, Delete):**
   - Entered `"Buy groceries"` and clicked **Add Task**. The task appeared immediately in the list.
   - Entered `"Finish FSD module"` and clicked **Add Task**.
   - Refreshed the browser (`F5` / reload): both `"Buy groceries"` and `"Finish FSD module"` persisted and rendered automatically from `localStorage`.
   - Clicked **Delete** on `"Buy groceries"`: it was removed from the DOM and `localStorage`, and refreshing confirmed only `"Finish FSD module"` remained.

2. **Boundary / Failure Case (Blank / Whitespace Input):**
   - Clicked **Add Task** with an empty input `""` and with spaces only `"     "`.
   - The app blocked submission, displayed `"Please enter a non-blank task."`, and did not save empty entries.

## What I Changed
- Connected the `#task-form` submit event to validate `.trim()` input before creating a task object.
- Implemented a **Delete** button on every rendered `<li>` task item that filters out the matching task ID.
- Wired `saveTasks()` after every add/delete mutation and `loadTasks()` on initial page load so tasks survive browser refreshes.

## One Thing I Learned
- Calling `JSON.stringify()` and `JSON.parse()` inside a `try...catch` block around `localStorage` ensures data persists across page reloads while safely handling corrupted or missing storage entries without crashing the UI.
