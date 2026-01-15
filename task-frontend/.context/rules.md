# Task Frontend - Coding Conventions

## File Organization

- **One component per file**
- **HTML**: Comments for sections, semantic tags only
- **CSS**: Organized by component, mobile-first
- **JavaScript**: Modules with clear exports

## Naming Conventions

### HTML Elements
- **IDs**: kebab-case, unique (`task-list`, `login-form`)
- **Classes**: kebab-case, descriptive (`.task-card`, `.btn-primary`)
- **Data attributes**: data-[name] (`data-task-id`, `data-status`)

### JavaScript
- **Variables**: camelCase (`taskList`, `userName`, `isLoading`)
- **Constants**: UPPER_SNAKE_CASE (`API_BASE_URL`, `MAX_TASKS`)
- **Functions**: camelCase, verbs (`fetchTasks`, `createTask`, `updateUI`)
- **Event handlers**: `handle<Event>` (`handleClick`, `handleSubmit`)

### CSS
- **Classes**: kebab-case (`.task-list`, `.btn-primary`)
- **Variables**: --kebab-case (`--primary-color`, `--spacing-unit`)
- **IDs**: Avoid (use classes instead)

## Must Follow

### HTML
```html
✅ Good: Semantic, clean
<main>
  <section class="tasks-container">
    <h1>My Tasks</h1>
    <ul id="task-list" class="task-list">
      <li class="task-card" data-task-id="123">
        <h3>Task Title</h3>
        <p>Description</p>
      </li>
    </ul>
  </section>
</main>

❌ Bad: Nested divs, no semantics
<div id="content">
  <div class="taskcontainer">
    <div class="task-card">
      <div class="title">Task Title</div>
    </div>
  </div>
</div>
```

### CSS
```css
✅ Good: Mobile-first, organized
/* Variables */
:root {
    --primary: #007bff;
    --spacing: 1rem;
}

/* Base */
body { font-family: system-ui; }

/* Components */
.task-card {
    padding: var(--spacing);
    border: 1px solid #ddd;
}

.task-card:hover {
    background: #f5f5f5;
}

/* Responsive */
@media (max-width: 768px) {
    .task-card { padding: calc(var(--spacing) / 2); }
}

❌ Bad: Desktop-first, !important
.task-card {
    padding: 16px !important;
    width: 400px;
}

@media (max-width: 768px) {
    .task-card { width: 100%; }
}
```

### JavaScript
```javascript
✅ Good: Clear modules, error handling
// TaskForm.js
const TaskForm = {
    render(task = {}) {
        return `
            <form id="task-form">
                <input type="text" name="title" value="${task.title || ''}">
                <button type="submit">Save</button>
            </form>
        `;
    },
    
    events() {
        document.getElementById('task-form')?.addEventListener('submit', async (e) => {
            e.preventDefault();
            try {
                const data = new FormData(e.target);
                await api.createTask(Object.fromEntries(data));
                notification.show('Task created!');
                this.unmount();
            } catch (error) {
                notification.error(error.message);
            }
        });
    },
    
    mount(selector) {
        const el = document.querySelector(selector);
        if (el) el.innerHTML = this.render();
        this.events();
    },
    
    unmount() {
        document.getElementById('task-form')?.remove();
    }
};

export { TaskForm };

❌ Bad: Inline HTML, no error handling
function createTaskForm() {
    document.body.innerHTML += '<form>...</form>';
    document.querySelector('form').addEventListener('submit', (e) => {
        api.createTask(data);
    });
}
```

### API Calls
```javascript
✅ Good: Error handling, timeouts
async function fetchTasks() {
    try {
        const response = await fetch(`${API_BASE_URL}/api/tasks`, {
            headers: { 'Authorization': `Bearer ${getToken()}` },
            signal: AbortSignal.timeout(5000)
        });
        
        if (!response.ok) {
            if (response.status === 401) {
                handleUnauthorized();
                return;
            }
            throw new Error(`API error: ${response.status}`);
        }
        
        const data = await response.json();
        return data;
    } catch (error) {
        console.error('Fetch failed:', error);
        notification.error('Failed to load tasks');
        return null;
    }
}

❌ Bad: No error handling
function fetchTasks() {
    return fetch(`${API_BASE_URL}/api/tasks`)
        .then(r => r.json());
}
```

### DOM Manipulation
```javascript
✅ Good: Safe, accessible
function renderTasks(tasks) {
    const html = tasks.map(task => `
        <li class="task-card" data-task-id="${escapeHtml(task.id)}">
            <span class="task-title">${escapeHtml(task.title)}</span>
            <button class="btn-delete" aria-label="Delete task">×</button>
        </li>
    `).join('');
    
    const list = document.getElementById('task-list');
    if (list) list.innerHTML = html;
}

❌ Bad: XSS vulnerability, no escape
function renderTasks(tasks) {
    document.getElementById('task-list').innerHTML = 
        tasks.map(t => `<li>${t.title}</li>`).join('');
}
```

## Forbidden

- ❌ `eval()` - Major security risk
- ❌ Direct `innerHTML` with user input (use `textContent` or escape)
- ❌ Global variables (use modules/objects)
- ❌ Inline styles (use CSS classes)
- ❌ `var` (use `const`, `let`)
- ❌ `onclick` attributes (use event listeners)
- ❌ Hardcoded API URLs (use config)
- ❌ Forgotten `await` on async functions
- ❌ Multiple event listeners for same element (use delegation)
- ❌ Empty catch blocks

```javascript
❌ Forbidden examples
eval(userInput)  // Security vulnerability

document.getElementById('content').innerHTML = userInput  // XSS

var x = 5  // Use const/let

<button onclick="deleteTask(123)">Delete</button>  // Use addEventListener

const API_URL = 'http://localhost:8080/api'  // Hardcode

const data = fetchData()  // Missing await

button.addEventListener('click', handler)  // Every render creates new listener
button.addEventListener('click', handler)  // Multiple listeners
```

## Accessibility (a11y)

- ✅ Use semantic HTML (`<button>`, `<form>`, `<nav>`)
- ✅ Add `aria-label` for icons
- ✅ Use `<label>` for form inputs
- ✅ Color contrast ratio 4.5:1 for text
- ✅ Keyboard navigation support
- ✅ Focus visible on interactive elements

## Performance Guidelines

- Minimize DOM mutations (batch updates)
- Debounce search/filter inputs
- Lazy load images
- No large libraries (keep JavaScript <50KB)
- Cache API responses in LocalStorage
- Use CSS for animations (not JavaScript)

## Testing

- Test form validation
- Test API error handling
- Test DOM rendering
- No external dependencies needed for unit tests

## Browser DevTools Checklist

- ✅ No console errors
- ✅ No console warnings
- ✅ <50KB JavaScript
- ✅ <200KB CSS
- ✅ Lighthouse score >90
- ✅ No XSS vulnerabilities
- ✅ Keyboard navigation works