# Task Management Frontend - Project Structure

## File Structure

```
task-frontend/
├── index.html                  # Main HTML file
├── css/
│   ├── style.css              # Main stylesheet
│   ├── variables.css          # CSS variables (colors, spacing)
│   ├── reset.css              # CSS reset
│   └── responsive.css         # Media queries
├── js/
│   ├── app.js                 # Main app logic
│   ├── api.js                 # API client
│   ├── auth.js                # Authentication handling
│   ├── dom.js                 # DOM manipulation helpers
│   ├── storage.js             # LocalStorage wrapper
│   └── utils.js               # Utility functions
├── components/                # Reusable UI components
│   ├── TaskForm.js            # Task creation/edit form
│   ├── TaskList.js            # Task list rendering
│   ├── TaskCard.js            # Single task component
│   ├── Modal.js               # Modal dialog
│   └── Notification.js        # Toast notifications
├── pages/                     # Page components
│   ├── LoginPage.js           # Login page
│   ├── TasksPage.js           # Main tasks page
│   └── ProfilePage.js         # User profile
├── assets/
│   ├── images/
│   │   ├── logo.svg
│   │   └── icons/
│   └── fonts/
├── .context/
│   ├── structure.md
│   ├── rules.md
│   └── decisions.md
├── .dockerignore
├── docker/
│   ├── Dockerfile             # Nginx serving static files
│   └── nginx.conf             # Nginx configuration
├── .gitignore
├── README.md
└── package.json               # Dependencies (optional, for npm scripts)
```

## Tech Stack

| Area              | Technology        | Notes                      |
|-------------------|-------------------|----------------------------|
| HTML              | HTML5             | Semantic markup            |
| CSS               | CSS3              | Grid, Flexbox, CSS vars    |
| JavaScript        | ES2021+           | No build tool, vanilla JS  |
| API Communication | Fetch API         | Native browser API         |
| Storage           | LocalStorage      | Client-side state          |
| Container         | Docker + Nginx    | Production-ready serving   |
| Server            | Nginx             | Reverse proxy + static     |

## Key Files & Purpose

| File              | Purpose                           | Dependencies           |
|-------------------|-----------------------------------|------------------------|
| `index.html`      | Entry point, page structure       | CSS files              |
| `js/app.js`       | App initialization, routing       | api.js, components     |
| `js/api.js`       | HTTP requests to backend          | auth.js                |
| `components/`     | Reusable UI modules               | dom.js, app.js         |
| `js/auth.js`      | JWT token management              | storage.js             |
| `css/style.css`   | Main styles                       | variables.css          |

## API Integration Points

```
Frontend (localhost:3000)
    ↓
    ├─→ POST /api/auth/login
    ├─→ POST /api/auth/register
    ├─→ GET /api/tasks
    ├─→ POST /api/tasks
    ├─→ PUT /api/tasks/:id
    ├─→ DELETE /api/tasks/:id
    └─→ GET /health
Backend (localhost:8080)
```

## Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+
- No IE11 support (ES2021 syntax)

## Page Routes (Client-side)

```
/                     # Login page (if not authenticated)
/tasks                # Main tasks page
/tasks/:id            # Task detail/edit
/profile              # User profile page
```

## Storage Schema

```javascript
// LocalStorage keys
localStorage.tasks = JSON.stringify([...])      // Cached tasks
localStorage.user = JSON.stringify({...})       // User info
localStorage.token = "jwt-token-here"           // Auth token
localStorage.theme = "light"                    // Theme preference
```

## Component Structure

```javascript
// Each component exports an object with:
{
    render(data) { ... }        // Returns HTML string
    events() { ... }            // Registers event listeners
    mount(selector) { ... }     // Mounts to DOM
    unmount() { ... }           // Cleans up
}
```

## Environment Configuration

```javascript
// config.js (or hardcoded in api.js)
const API_BASE_URL = process.env.API_URL || 'http://localhost:8080';
const JWT_TOKEN_KEY = 'token';
const REFRESH_INTERVAL = 30000; // 30 seconds
```

## Running the Project

```bash
# Development (simple-http-server or Python)
python -m http.server 3000

# Or with Node.js (if installed)
npx http-server -p 3000

# Docker production
docker-compose up
# Runs on http://localhost:3000

# Build for production
# (No build step needed, files are ready)
```

## Performance Notes

- No build process (files served directly)
- No framework overhead
- Minimal JavaScript (~30KB total)
- CSS Grid/Flexbox for layouts
- LocalStorage for offline capability
- Lazy loading of images

## Future Enhancements

- [ ] Add Service Worker for offline support
- [ ] Add PWA manifest
- [ ] Add Webpack bundling (optional)
- [ ] Add dark mode toggle
- [ ] Add task filtering/search
- [ ] Add drag-and-drop task reordering
- [ ] Add WebSocket for real-time updates