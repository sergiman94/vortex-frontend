# Vortex Frontend

Frontend application for the Vortex software project -- a database management and visualization platform. Vortex provides a rich dashboard interface for connecting to, managing, and visualizing data from multiple database engines, including interactive 3D graph representations of database structures.

## Tech Stack

- **React** 17.0.2 (bootstrapped with Create React App)
- **Material-UI** 4.x (`@material-ui/core`, `@material-ui/icons`) for UI components and theming
- **React Router DOM** 5.x for client-side routing
- **Socket.IO Client** 4.x for real-time WebSocket communication with the backend
- **Axios** for REST API requests
- **Three.js** and **3D Force Graph** for interactive 3D data visualizations
- **Chartist** / **React Chartist** for chart rendering
- **React JVectorMap** for geographic map visualizations
- **React Table** 7.x for data tables
- **Node-Sass** / SCSS for styling
- **Gulp** for post-build license injection

## Prerequisites

- **Node.js** (compatible with React Scripts 4.x; Node 14 or 16 recommended)
- **npm** (comes with Node.js)
- A running instance of the [Vortex backend](http://localhost:3000) API and WebSocket server

## Getting Started

### Installation

```bash
npm install
```

### Development

```bash
npm start
```

The app runs on **port 3001** by default and expects the backend API at `http://localhost:3000`.

### Production Build

```bash
npm run build
```

This runs `react-scripts build` followed by a Gulp task that prepends license headers to the built assets.

### Other Scripts

| Command | Description |
|---|---|
| `npm test` | Run tests with Jest (jsdom environment) |
| `npm run lint:check` | Run ESLint checks on JS/JSX files |
| `npm run lint:fix` | Auto-fix ESLint issues |
| `npm run compile-sass` | Compile SCSS to CSS |
| `npm run minify-sass` | Compile SCSS to minified CSS |
| `npm run install:clean` | Clean install -- removes `node_modules` and `package-lock.json`, then reinstalls and starts |

## Project Structure

```
src/
├── assets/               # Static assets (images, SCSS styles, JSS style definitions)
├── components/           # Reusable UI components
│   ├── Accordion/
│   ├── Card/             # Card, CardHeader, CardBody, CardFooter, CardIcon, etc.
│   ├── CustomButtons/
│   ├── CustomDropdown/
│   ├── CustomInput/
│   ├── Grid/             # GridContainer, GridItem layout components
│   ├── Navbars/          # Admin and Auth navigation bars
│   ├── ReactTable/
│   ├── Sidebar/
│   ├── Snackbar/
│   ├── Table/
│   ├── Timeline/
│   ├── Typography/
│   ├── Wizard/
│   └── ...
├── context/
│   └── connectionContext/ # React Context + Reducer for database connection state and Socket.IO communication
├── layouts/
│   ├── Admin.js          # Main admin layout (authenticated views)
│   ├── Auth.js           # Authentication layout
│   └── RTL.js            # Right-to-left layout
├── models/
│   └── credentials.js    # Credential data model
├── modules/
│   ├── dashboard/        # Main dashboard view with charts, maps, and stats cards
│   ├── databases/
│   │   └── connections/  # Database connection management (create, test, edit, delete)
│   ├── threejs/          # Three.js graph visualization components
│   ├── utils/            # Shared utilities, API constants, and 3D force graph component
│   └── vortexNotion/
│       ├── databox/      # Databox module
│       └── graphs/       # Graph visualization with connection selector and 3D rendering
├── routes.js             # Route definitions mapping paths to components
├── variables/            # Chart and general configuration variables
├── views/                # Additional view pages (Calendar, Charts, Forms, Maps, Pages, Tables, Widgets)
└── index.js              # Application entry point
```

## Architecture Overview

### Routing

The application uses three layout wrappers:

- `/admin/*` -- Main application views (dashboard, database connections, graph visualizations)
- `/auth/*` -- Authentication pages
- `/rtl/*` -- Right-to-left layout variant

The root path (`/`) redirects to `/admin/dashboard`.

### Key Modules

- **Dashboard** (`/admin/dashboard`) -- Overview with stat cards, charts (daily sales, email subscriptions, completed tasks), a global sales map, and listing management.
- **Database Connections** (`/admin/databases-connections`) -- Create, test, edit, and delete database connections. Supports MySQL, PostgreSQL, and MongoDB. Connections are managed via REST API calls and real-time Socket.IO events.
- **Vortex Notion Graphs** (`/admin/vortex-notion-datagraph`) -- Select an active database connection and visualize its structure as an interactive 3D force-directed graph using Three.js.

### State Management

The application uses React Context with a reducer pattern (`ConnectionContext`) to manage:

- WebSocket (Socket.IO) communication with the backend
- Database connection state (testing, opening, and managing connections)
- Graph node data for visualization

### Backend Communication

- **REST API** (via Axios): CRUD operations for database connections at `http://localhost:3000/v1/connections`
- **WebSocket** (via Socket.IO): Real-time events for testing connections, opening connections, and requesting graph node data

## Configuration

API endpoints are defined in `src/modules/utils/utils.js`:

- `API_URL` -- Backend server URL (default: `http://localhost:3000`)
- `API_CONNECTIONS` -- Connections API endpoint (default: `http://localhost:3000/v1/connections`)

The base URL for module imports is configured in `jsconfig.json` to use `src/` as the base path, enabling absolute imports like `import Foo from "components/Foo/Foo.js"`.

## License

This project's UI layer is based on [Material Dashboard PRO React v1.10.0](https://www.creative-tim.com/product/material-dashboard-pro-react) by Creative Tim.
