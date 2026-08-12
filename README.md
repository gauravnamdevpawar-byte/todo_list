# Todo List Application

A simple, elegant, and fully functional todo list web application built with HTML, CSS, and JavaScript.

## Features

✅ **Add Tasks** - Quickly add new tasks with the input field
✅ **Mark as Complete** - Check off tasks as you complete them
✅ **Delete Tasks** - Remove tasks you no longer need
✅ **Task Statistics** - View total, completed, and remaining tasks at a glance
✅ **Persistent Storage** - Your tasks are automatically saved in browser localStorage
✅ **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
✅ **Keyboard Support** - Press Enter to quickly add tasks

## Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No installation or dependencies required

### Running the Application

1. Open the `index.html` file directly in your web browser, or
2. Serve it using a local web server:
   ```bash
   # Using Python 3
   python -m http.server 8000
   
   # Using Python 2
   python -m SimpleHTTPServer 8000
   
   # Using Node.js (with http-server)
   npx http-server
   ```

3. Navigate to `http://localhost:8000` (or the appropriate port)

## Usage

### Adding a Task
1. Type your task in the input field that says "Add a new task..."
2. Click the "Add" button or press Enter
3. The task appears in your todo list

### Completing a Task
- Click the checkbox next to a task to mark it as complete
- The task text will become strikethrough and appear faded

### Deleting a Task
- Click the "Delete" button on the right side of any task to remove it

### Viewing Statistics
- At the bottom of the app, you'll see:
  - **Total**: All tasks you've created
  - **Completed**: Tasks you've marked as done
  - **Remaining**: Tasks still pending

## Technical Details

### Technologies Used
- **HTML5** - Semantic structure
- **CSS3** - Modern styling with gradients and flexbox
- **JavaScript (Vanilla)** - No frameworks or dependencies
- **LocalStorage API** - Client-side data persistence

### Data Storage
All tasks are stored in your browser's localStorage under the key `todos`. This means:
- Your tasks persist between browser sessions
- Your tasks are stored locally on your computer (not on any server)
- Clearing browser data will delete your tasks

### Browser Compatibility
- Chrome/Chromium 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## File Structure

```
todo_list/
├── index.html      # Main application file (HTML, CSS, JavaScript combined)
└── README.md       # This documentation file
```

## Customization

### Changing Colors
Edit the CSS variables in the `<style>` section:
- Primary color: `#667eea` (purple-blue)
- Accent color: `#764ba2` (darker purple)
- Danger color: `#ff6b6b` (red for delete)

### Adding Features
The JavaScript is organized into simple functions that can be easily modified:
- `addTodo()` - Add new task
- `toggleTodo(index)` - Mark task complete/incomplete
- `deleteTodo(index)` - Remove a task
- `renderTodos()` - Display all tasks
- `saveTodos(todos)` - Save to localStorage
- `loadTodos()` - Load from localStorage

## Tips & Tricks

- **Auto-save**: All changes are automatically saved to your browser
- **Keyboard shortcut**: Press Enter while typing to add a task quickly
- **Task completion**: Tasks remain in your list even when marked complete for reference
- **Backup your tasks**: Export your localStorage data periodically if important

## Limitations

- Tasks are stored locally in your browser (no cloud sync)
- Clearing browser cache/data will delete tasks
- No user accounts or login system
- Single device storage only (not synchronized across devices)

## Future Enhancements

Possible improvements:
- Cloud storage integration
- Task categories/tags
- Due dates and reminders
- Task priority levels
- Dark mode toggle
- Export/import functionality
- Multi-device synchronization

## License

Free to use and modify for personal or commercial projects.

## Support

For issues or questions, feel free to reach out or open an issue on the repository.

