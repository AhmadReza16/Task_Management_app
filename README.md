# TaskFlow

TaskFlow is a modern and responsive task management application built with React. It provides a clean workspace for creating, organizing, tracking, and analyzing tasks through multiple views including a dashboard, Kanban board, calendar, and analytics.

The application is designed as a frontend-focused productivity project and uses browser Local Storage to persist tasks, preferences, notifications, and profile information without requiring a backend.

---

## Live Demo

TaskFlow is deployed on Vercel.

**Live Application:** https://task-management-app-six-lac.vercel.app/

---

## Features

### Task Management

- Create new tasks
- Edit existing tasks
- Delete tasks
- Track task status
- Set task priorities
- Add due dates
- Search and filter tasks
- Persist tasks using Local Storage

### Dashboard

- Workspace overview
- Task statistics
- Recent task information
- Progress tracking
- Quick access to important task information

### Kanban Board

- Organize tasks by status
- Drag and drop tasks between columns
- Responsive Kanban layout
- Show or hide completed tasks
- Task status updates through drag and drop

### Calendar

- Monthly calendar view
- Navigate between months
- View tasks based on due dates
- Open task information for selected dates
- Highlight the current date
- Responsive calendar interface

### Analytics

- Task progress overview
- Completion statistics
- Status distribution
- Priority-based insights
- Visual analytics and productivity information

### Notifications

- Notification dropdown
- Unread notification count
- Mark notifications as read
- Deadline reminders
- Task activity notifications
- Responsive notification panel

### Profile

- Custom profile name
- Custom role
- Profile preview
- Dynamic Navbar profile
- Responsive profile dropdown
- Profile information persisted in Local Storage

### Settings

- Dark mode
- Show or hide completed tasks
- Calendar highlight preferences
- Profile customization
- Export tasks as JSON
- Import and validate task backups
- Clear all tasks
- Reset application settings
- Workspace statistics
- Application information

### Responsive Design

TaskFlow is designed to work across:

- Desktop
- Laptop
- Tablet
- Mobile devices

The interface includes responsive navigation, dropdowns, task views, calendar layouts, and mobile-friendly interactions.

---

## Tech Stack

TaskFlow is built using:

- React
- Vite
- Tailwind CSS
- React Router
- Context API
- Local Storage
- React Hot Toast
- Hello Pangea DnD
- Lucide React
- Framer Motion

---

## Core Libraries

| Library          | Purpose                       |
| ---------------- | ----------------------------- |
| React            | User interface                |
| Vite             | Development and build tool    |
| Tailwind CSS     | Styling and responsive design |
| React Router     | Client-side navigation        |
| Context API      | Shared application state      |
| Hello Pangea DnD | Kanban drag and drop          |
| React Hot Toast  | Toast notifications           |
| Lucide React     | Application icons             |
| Framer Motion    | UI animations                 |

---

## Application Pages

TaskFlow contains the following main pages:

- Dashboard
- Board
- Calendar
- Analytics
- Settings

Each page is designed to provide a focused task management experience while maintaining a consistent interface across the application.

---

## Data Persistence

TaskFlow currently works as a frontend application without a backend server.

Application data is stored using browser **Local Storage**, including:

- Tasks
- User preferences
- Theme settings
- Profile information
- Notifications
- Other persistent workspace state

Because Local Storage is browser-specific, data will not automatically synchronize between different browsers or devices.

---

## Backup and Restore

TaskFlow includes built-in task backup functionality.

Users can:

1. Export their tasks as a JSON backup file.
2. Import a previously exported TaskFlow backup.
3. Validate imported task data before restoring it.
4. Clear all stored tasks when required.

This provides a simple way to preserve task information without requiring a database.

---

## Installation

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- Git

### Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Move into the project directory:

```bash
cd taskflow
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Vite will display the local development URL in the terminal.

---

## Available Scripts

Start the development server:

```bash
npm run dev
```

Run ESLint:

```bash
npm run lint
```

Create a production build:

```bash
npm run build
```

Preview the production build:

```bash
npm run preview
```

---

## Production Build

To generate the optimized production version:

```bash
npm run build
```

The production files will be generated inside:

```text
dist/
```

You can test the production build locally using:

```bash
npm run preview
```

---

## Project Status

**Version:** 1.0.0  
**Status:** Completed  
**Last Updated:** November 2026

---
