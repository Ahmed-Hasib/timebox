Phase 1 — Monorepo foundation and architecture
Codex Prompt — Phase 1
Create a professional monorepo productivity application using a single Laravel 12 project with React + TypeScript frontend inside the same codebase.

Tech stack:
- Laravel 12
- PHP 8.2
- MySQL
- React + TypeScript
- Vite
- Material UI
- Tailwind CSS
- Laravel Sanctum
- React Router
- React Hook Form
- Zod
- Zustand
- Day.js
- Rich text editor support

Architecture requirements:
- Single Laravel project monorepo
- React frontend inside resources/js
- REST API backend in Laravel
- Repository pattern for data access
- Service layer for business logic
- API Resource classes for responses
- Form Request classes for validation
- Modular folder structure for frontend and backend
- Clean reusable components and utilities
- Mobile-friendly
- Dark/light mode support
- Professional SaaS-quality code organization

Please generate:
1. The full folder structure for backend and frontend
2. Recommended package installation commands
3. Laravel + React + Vite integration approach
4. Repository pattern structure
5. API Resource usage strategy
6. Suggested coding conventions
7. Sample route organization
8. Environment setup for MySQL and mail
9. Monorepo architecture explanation


Phase 2 — Base application shell and frontend layout
Codex Prompt — Phase 2
Set up the frontend shell for the Laravel monorepo React app.

Requirements:
- React + TypeScript app inside resources/js
- React Router setup
- Material UI + Tailwind CSS combined properly
- Global app layout
- Protected layout for authenticated pages
- Public layout for auth pages
- Responsive sidebar
- Top navbar
- Theme toggle dark/light mode
- Reusable page container
- Reusable card, button, modal, input wrappers
- Zustand or Context for app state
- Axios API client with interceptors
- Centralized routes and feature-based folder structure

Generate:
1. App.tsx
2. main.tsx
3. Router structure
4. Public and private layouts
5. Sidebar menu structure
6. Top navbar
7. Theme provider setup
8. Shared UI component architecture
9. API utility setup


Phase 3 — Authentication system
Codex Prompt — Phase 3
Build a complete authentication system inside the Laravel monorepo productivity app.

Requirements:
- Register
- Login
- Logout
- Forgot password
- Reset password
- Email verification optional
- Profile details
- Change password
- Sanctum authentication
- React auth pages
- Form Request validation
- API Resource responses
- Repository pattern for user/profile handling
- Service classes for auth workflows
- Proper error handling
- Mobile responsive UI
- Dark/light mode support

Backend architecture requirements:
- Controllers in app/Http/Controllers/Api/Auth
- Requests in app/Http/Requests/Auth
- Resources in app/Http/Resources/Auth
- Repositories in app/Repositories
- Services in app/Services/Auth

Frontend architecture requirements:
- Feature folder resources/js/features/auth
- pages, components, hooks, api, types

Generate:
1. migrations if needed
2. auth controllers
3. auth service layer
4. auth repository interfaces and implementations
5. form request classes
6. resource classes
7. sanctum setup
8. frontend auth pages
9. auth store/context
10. protected route guard


Phase 4 — Core database schema for full productivity system
Codex Prompt — Phase 4
Design and generate the full database schema for a professional timebox productivity application.

Main modules:
- users
- user_profiles
- notification_settings
- off_days
- holidays
- projects
- goals
- tasks
- task_categories
- habits
- habit_logs
- daily_logs
- timeboxes
- notes
- reward_transactions
- productivity_scores
- calendar_events

Requirements:
- MySQL compatible
- Laravel migrations
- proper foreign keys
- soft deletes where useful
- enum usage where useful
- repository pattern friendly design
- support for tasks and habits on the same date
- support for reward and penalty system
- support for start/end day email automation
- scalable for future SaaS usage

Generate:
1. complete migration files
2. ERD style explanation
3. all model relationships
4. enums recommendation
5. useful indexes
6. nullable relation notes
7. naming convention standards



Phase 5 — Backend base architecture with repository pattern
Codex Prompt — Phase 5
Create the backend base architecture for the Laravel productivity monorepo using repository pattern, service layer, and API Resources.

Requirements:
- Repository interfaces under app/Repositories/Contracts
- Eloquent repository implementations under app/Repositories/Eloquent
- Service classes under app/Services
- API Resources under app/Http/Resources
- Form Requests under app/Http/Requests
- Controllers should stay thin
- Business logic should go into services
- Data access should go into repositories
- Standard API response pattern
- Pagination response support
- Filtering and search support
- Error handling support

Generate:
1. base repository interface
2. base eloquent repository
3. sample service base structure
4. sample API response trait/helper
5. sample resource collection pattern
6. example implementation for Task module
7. service container bindings
8. clean architecture explanation

Phase 6 — Dashboard foundation
Codex Prompt — Phase 6
Build the authenticated dashboard for the productivity app.

Dashboard must show:
- today's task summary
- today's habit summary
- reward points
- productivity score
- active goals
- active projects
- today's timeboxes
- quick add actions
- weekly completion stats
- upcoming off-days and holidays
- recent notes
- start-day and end-day email status

Requirements:
- React + TypeScript
- Material UI + Tailwind CSS
- Professional SaaS dashboard design
- Mobile friendly
- Dark/light mode support
- Reusable stat cards
- Chart components
- Clean API integration pattern
- Feature folder structure

Generate:
1. dashboard page
2. dashboard widgets
3. summary cards
4. chart placeholders or real charts
5. dashboard API endpoints
6. dashboard service and repository structure
7. resource classes for dashboard data


Phase 7 — Task management module
Codex Prompt — Phase 7
Build the full task management module for the Laravel monorepo productivity app.

Task features:
- create task
- update task
- delete task
- mark as completed
- mark as in progress
- mark as missed
- due date
- priority
- category
- project relation
- goal relation
- notes
- estimated duration
- daily checklist support
- filter by today, upcoming, overdue, completed
- search and pagination

Backend requirements:
- repository pattern
- service class
- request validation
- API Resources
- clean controllers

Frontend requirements:
- resources/js/features/tasks
- task list page
- task create/edit dialog
- task detail drawer or page
- filter bar
- search input
- responsive cards/table layout

Generate:
1. task migrations if needed
2. task repository contract and implementation
3. task service
4. task controller
5. task requests
6. task resources
7. task React pages and components
8. task API client code
9. dashboard task widget


Phase 8 — Habit tracking module
Codex Prompt — Phase 8
Build the full habit tracking module for the Laravel monorepo productivity app.

Habit requirements:
- create good habit
- create bad habit
- daily, weekly, custom frequency
- streak tracking
- daily log entry
- mark completed or failed
- notes per log
- optional target count
- support both positive and negative habits
- dashboard summary
- calendar integration
- same-day tracking together with tasks

Architecture requirements:
- repository pattern
- service layer
- form requests
- API Resources
- modular React feature folder

Frontend requirements:
- habit list page
- habit tracker page
- daily habit cards
- streak indicators
- good/bad habit UI distinction
- mobile friendly
- dark/light mode

Generate:
1. migrations for habits and habit_logs
2. repository and service layer
3. controllers and requests
4. resource classes
5. React habit pages and components
6. daily logging endpoints
7. streak logic
8. dashboard habit widget


Phase 9 — Reward and penalty system
Codex Prompt — Phase 9
Build a reward and penalty engine for the productivity app.

System requirements:
- points for completing tasks
- extra points for priority tasks
- points for completing good habits
- penalty for missed tasks
- penalty for bad habit occurrences
- optional daily bonus
- reward transaction history
- current reward balance
- future-ready badge or level support

Architecture:
- reward calculation must be in service classes
- repository pattern for transactions
- API Resources for output
- configurable scoring rules
- clean integration with task and habit modules

Generate:
1. reward_transactions migration
2. reward repository contract and implementation
3. reward calculation service
4. methods to trigger rewards on task/habit updates
5. reward summary endpoint
6. reward history endpoint
7. React reward page
8. reward dashboard cards


Phase 10 — Productivity score and analytics
Codex Prompt — Phase 10
Build the productivity analytics module for the monorepo productivity app.

Productivity requirements:
- daily productivity score
- weekly productivity score
- monthly trend
- task completion contribution
- good habit contribution
- bad habit avoidance contribution
- goal progress contribution
- timebox completion contribution
- reward trend
- status labels: excellent, good, average, low, critical

Architecture requirements:
- productivity calculation service
- daily snapshot table
- repository pattern
- resource classes
- analytics endpoints
- dashboard integration

Frontend requirements:
- analytics page
- charts
- status badges
- weekly and monthly summary cards
- mobile responsive design

Generate:
1. productivity_scores migration
2. analytics repository
3. analytics service
4. score formulas
5. controller and resources
6. React analytics page
7. reusable chart components
8. dashboard analytics widget


Phase 11 — Goal management module
Codex Prompt — Phase 11
Build the goal management module for the productivity app.

Goal requirements:
- create, update, delete goals
- goal types: work, learning, personal, health, habit
- attach tasks to goals
- optional project relation
- target date
- progress percentage
- status: active, paused, completed, failed
- checklist and learning item support
- notes
- auto progress updates from linked tasks/habits

Architecture requirements:
- repository pattern
- service layer
- API Resources
- clean validation
- React feature folder organization

Frontend requirements:
- goal list page
- goal create/edit form
- goal detail page
- progress bars
- mobile friendly cards
- dark/light mode support

Generate:
1. migrations
2. repository/service/controller
3. requests/resources
4. progress calculation logic
5. React pages and components
6. dashboard goal widget




Phase 12 — Project management module
Codex Prompt — Phase 12
Build the project management module for the productivity monorepo app.

Project requirements:
- create, edit, delete projects
- project title and description
- status
- deadline
- priority
- relation with tasks and goals
- progress tracking
- project notes
- project statistics
- project detail dashboard

Architecture requirements:
- repository pattern
- service classes
- API Resources
- proper request validation

Frontend requirements:
- project list page
- project details page
- project summary cards
- progress charts
- linked task and goal sections
- mobile friendly

Generate:
1. project migrations if needed
2. repository/service/controller structure
3. resources and requests
4. project progress logic
5. React pages/components
6. dashboard active project widget


Phase 13 — Timebox planner module
Codex Prompt — Phase 13
Build the timebox planning module for the productivity app.

Timebox requirements:
- create daily time blocks
- each block has title, start time, end time, date
- optional task relation
- optional project relation
- optional goal relation
- status: planned, completed, skipped
- note field
- daily summary
- reorder blocks
- dashboard integration

Architecture requirements:
- repository pattern
- service layer
- API Resources
- validation with Form Requests

Frontend requirements:
- daily planner page
- timebox cards or timeline UI
- add/edit timebox modal
- drag and drop optional
- mobile friendly
- dark/light mode support

Generate:
1. timeboxes migration
2. repository/service/controller
3. requests/resources
4. React planner page
5. timeline or block UI
6. daily summary widget


Phase 14 — Calendar and unified daily work view
Codex Prompt — Phase 14
Build a unified calendar module for the productivity app.

Calendar requirements:
- show tasks by date
- show habits by date
- show timeboxes by date
- show holidays and off-days
- show productivity score indicators
- show notes markers
- date click opens daily detail panel
- month view
- week view
- day summary view

Architecture requirements:
- backend aggregation endpoint
- repository and service support
- resource classes for calendar payloads

Frontend requirements:
- React calendar page
- reusable calendar components
- responsive design
- dark/light mode
- daily side panel or modal

Generate:
1. calendar aggregation service
2. calendar controller and resources
3. API structure
4. React calendar page
5. date detail drawer
6. productivity color indicator logic


Phase 15 — Notification settings module
Codex Prompt — Phase 15
Build the notification settings module for the productivity app.

Settings requirements:
- enable or disable start-of-day email
- enable or disable end-of-day email
- set start email time
- set end email time
- timezone field
- email frequency options if useful
- skip off-days
- skip holidays
- manage custom email preferences

Architecture requirements:
- repository pattern
- service layer
- API Resources
- request validation
- user-specific settings

Frontend requirements:
- settings page
- notification tab
- toggle switches
- time pickers
- responsive design
- dark/light mode

Generate:
1. notification settings migration
2. repository/service/controller
3. requests/resources
4. React settings notification page
5. API integration


Phase 16 — Off-days and holidays management
Codex Prompt — Phase 16
Build the off-days and holidays management module for the productivity app.

Requirements:
- weekly off-day selection
- custom special off-days
- holiday list
- holiday title and date
- ability to exclude emails and planning on these dates
- calendar integration

Architecture requirements:
- repository pattern
- service layer
- API Resources
- proper validations

Frontend requirements:
- settings section for off-days and holidays
- holiday CRUD
- weekday selectors
- mobile friendly UI

Generate:
1. migrations for off_days and holidays
2. repository/service/controller
3. requests/resources
4. React settings pages/components
5. calendar integration support


Phase 17 — Work habit settings and routine builder
Codex Prompt — Phase 17
Build the Work Habit settings and routine builder module.

Requirements:
- user can define default daily goals
- default tasks
- good habits
- bad habits to avoid
- preferred work routine
- work hour preferences
- motivational notes
- rich text notes
- dashboard integration

Architecture requirements:
- repository pattern
- service layer
- resource classes
- clean backend structure

Frontend requirements:
- settings page for work habits
- rich text editor
- routine builder UI
- reusable forms
- dark/light mode
- mobile friendly

Generate:
1. data model and migration suggestions
2. repository/service/controller
3. requests/resources
4. React settings work habit page
5. editor integration
6. dashboard routine summary widget


Phase 18 — Daily log and reflection system
Codex Prompt — Phase 18
Build the daily log and reflection module for the productivity app.

Requirements:
- user can write what was planned today
- what was completed today
- what was learned today
- blockers
- tomorrow focus
- daily reflection note
- link with date
- rich text support
- show summary on dashboard and calendar day details

Architecture requirements:
- repository pattern
- service layer
- API Resources
- request validation

Frontend requirements:
- daily log page
- rich text editor
- daily summary card
- date-based access
- mobile friendly

Generate:
1. daily_logs migration
2. repository/service/controller
3. requests/resources
4. React daily log page
5. daily summary component



Phase 19 — Start-of-day and end-of-day email system
Codex Prompt — Phase 19
Build the automated email reminder system for the productivity app.

Email requirements:
- start-of-day email
- end-of-day email
- user-specific timing
- skip off-days and holidays
- use notification settings
- queue jobs
- scheduler support
- mail templates
- email sending logs if useful

Start-of-day email content:
- today's tasks
- today's habits
- main goals
- key projects
- timebox summary
- motivation

End-of-day email content:
- completed tasks
- incomplete tasks
- habit performance
- productivity score
- reward and penalty summary
- reflection summary

Architecture requirements:
- Laravel scheduler
- jobs
- mailables
- repository/service support
- clean triggering logic

Generate:
1. mailables
2. jobs
3. console commands if useful
4. scheduler setup
5. service classes for email preparation
6. frontend status display widgets
7. optional email log migration



Phase 20 — Notes module
Codex Prompt — Phase 20
Build a notes module for the productivity app.

Requirements:
- create, edit, delete notes
- rich text support
- optional linking with task, goal, project, or date
- searchable notes
- note categories optional
- dashboard recent notes widget

Architecture requirements:
- repository pattern
- service layer
- API Resources
- Form Requests

Frontend requirements:
- notes list page
- note editor page or modal
- search
- responsive design
- dark/light mode

Generate:
1. notes migration
2. repository/service/controller
3. requests/resources
4. React notes pages/components
5. dashboard notes widget


Phase 21 — API utilities and frontend utilities
Codex Prompt — Phase 21
Refactor the monorepo productivity app with professional utilities for both backend and frontend.

Backend utility requirements:
- API response helper
- date helper
- productivity helper
- scoring helper
- enum support
- constants
- reusable query filters
- pagination helper

Frontend utility requirements:
- API client abstraction
- reusable fetch/mutation helpers
- date formatting helpers
- theme helpers
- status badge helpers
- reusable table and modal patterns
- constants and types

Generate:
1. backend utility folder structure
2. frontend utility folder structure
3. helper examples
4. reusable patterns
5. coding standards for utilities


Phase 22 — Shared reusable components system
Codex Prompt — Phase 22
Create a professional reusable component system for the frontend of the productivity app.

Requirements:
- shared buttons
- shared text fields
- shared select fields
- date picker wrappers
- modal wrappers
- drawer wrappers
- stat cards
- empty state
- loading state
- error state
- status badge
- section header
- page header
- reusable form layout
- dashboard widgets
- calendar cards

Use:
- Material UI base
- Tailwind for layout/styling refinements
- TypeScript props
- feature-friendly organization

Generate:
1. recommended component folder structure
2. reusable component code patterns
3. naming conventions
4. design consistency rules
5. example shared components


Phase 23 — Role of API Resources and standard response format
Codex Prompt — Phase 23
Refactor the Laravel API layer of the productivity app to use API Resources consistently.

Requirements:
- single item resources
- collection resources
- paginated resources
- nested resource handling
- standardized success response structure
- standardized validation and error format
- proper metadata where useful

Generate:
1. resource strategy
2. base resource approach if useful
3. example for TaskResource, HabitResource, GoalResource, ProjectResource
4. collection and pagination examples
5. response format conventions


Phase 24 — Production-ready cleanup and best practices
Codex Prompt — Phase 24
Refactor the Laravel monorepo productivity app for production readiness.

Requirements:
- consistent folder structure
- clean architecture
- repository pattern review
- service class review
- resource usage review
- route organization
- request validation consistency
- exception handling
- logging strategy
- queue and scheduler readiness
- seeders and factories
- demo data
- README setup steps
- environment examples
- coding standards
- future SaaS scalability notes

Generate:
1. cleanup checklist
2. recommended final folder structure
3. code quality checklist
4. README structure
5. production deployment notes
6. local development notes
7. testing recommendations

