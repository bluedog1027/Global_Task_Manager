# Global Task Manager (GTM)

A SharePoint Framework (SPFx) solution for managing company-wide task assignments, dependencies, and workflow automation through Excel template uploads.

## Overview

Global Task Manager enables organizations to:
- **Assign and track tasks** across teams and departments
- **Upload Excel templates** that automatically generate ordered task workflows
- **Manage task dependencies** — tasks remain blocked until their predecessors are completed
- **Visualize project timelines** with Gantt charts and dependency chains

## Architecture

**Platform:** SharePoint Framework (SPFx) — no Power Automate or external services required.

### SPFx Web Parts

| Web Part | Description |
|----------|-------------|
| **Task Dashboard** | Main hub — filterable by project, status, assignee, priority |
| **My Tasks** | Personal task view for individual employees |
| **Template Upload** | Admin interface to upload Excel templates and create task workflows |
| **Project Launcher** | Create projects from templates, assign users, kick off tasks |
| **Task Detail Panel** | Side panel with task details, comments, and dependency visualization |
| **Gantt/Timeline** | Visual dependency chain and project timeline |

### SharePoint Lists

| List | Purpose |
|------|---------|
| GTM Projects | Groups tasks under a project/workflow instance |
| GTM Tasks | Main task list with status, assignment, dependencies, order |
| GTM Task Templates | Template definitions created from Excel uploads |
| GTM Template Steps | Individual steps within a template (order + dependencies) |
| GTM Task History | Activity log — comments, status changes, reassignments |

### SharePoint Groups

| Group | Permission Level | Scope |
|-------|-----------------|-------|
| GTM Admins | Full Control | Manage all lists, templates, and settings |
| GTM Managers | Edit | Create projects, assign tasks, view all |
| GTM Members | Contribute | View and update their own tasks |
| GTM Viewers | Read | Read-only access |

## Excel Template Format

Templates uploaded by admins should follow this format:

| Column | Type | Description |
|--------|------|-------------|
| Step Name | Text | Name of the task step |
| Description | Text | Detailed step description |
| Order | Number | Execution order (1, 2, 3...) |
| Depends On Steps | Text | Comma-separated order numbers (e.g., "1,3") |
| Default Assignee Role | Text | Role-based assignment (e.g., "Project Manager") |
| Estimated Duration Days | Number | Expected days to complete |
| Is Milestone | Yes/No | Whether this step is a milestone |

## Project Structure

```
Global_Task_Manager/
├── src/
│   ├── webparts/
│   │   ├── taskDashboard/        # Task Dashboard web part
│   │   ├── myTasks/              # My Tasks web part
│   │   ├── templateUpload/       # Template Upload web part
│   │   ├── projectLauncher/      # Project Launcher web part
│   │   ├── taskDetailPanel/      # Task Detail Panel web part
│   │   └── ganttTimeline/        # Gantt/Timeline web part
│   ├── services/                 # SharePoint list services, dependency engine
│   ├── models/                   # TypeScript interfaces and types
│   ├── utils/                    # Excel parser, helpers
│   └── common/
│       ├── components/           # Shared React components
│       └── styles/               # Shared styles
├── config/                       # SPFx configuration
├── sharepoint/assets/            # SharePoint deployment assets
├── docs/                         # Project documentation
├── templates/                    # Sample Excel templates
└── README.md
```

## Tech Stack

- **SPFx** (SharePoint Framework)
- **React** + **TypeScript**
- **Fluent UI** (Microsoft UI components)
- **SheetJS (xlsx)** for Excel parsing
- **PnPjs** for SharePoint REST API interactions

## Setup & Deployment

_Coming soon — project scaffolding in progress._

## Documentation

See the `docs/` folder and `Global_Task_Manager_Plan.docx` for the full project plan including detailed list schemas, dependency engine logic, and deployment instructions.

---

Built with 🦟 by Gnat
