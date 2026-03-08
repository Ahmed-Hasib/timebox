TIMEBOX PRODUCTIVITY SYSTEM
MASTER PRD + CODEX INSTRUCTION FILE
Version: 1.0
Architecture: Single Laravel Monorepo

============================================================
1. PRODUCT VISION
============================================================

Build a full professional productivity platform focused on:
- Task management
- Habit tracking
- Timeboxing
- Daily planning
- Reward and penalty scoring
- Productivity analytics
- Calendar-based work management
- Goal management
- Project management
- Daily reflection logs
- Start-of-day and end-of-day email automation
- Mobile-friendly professional UI
- Dark and light theme support

Core idea:
The system should help users manage tasks and habits together on the same daily workflow.
Each day should become a measurable productivity unit.

Primary daily flow:
- User logs in
- Sees today's focus view
- Manages tasks, habits, and timeboxes together
- Tracks progress through the day
- Gets reward/penalty updates
- Logs reflection at end of day
- Receives summary email based on settings

============================================================
2. ARCHITECTURE DECISION
============================================================

Project type:
Single Laravel monorepo.
Frontend and backend should exist in one project.

Tech stack:
- Laravel 12
- PHP 8.2
- MySQL
- React + TypeScript inside resources/js
- Vite
- Material UI
- Tailwind CSS
- Laravel Sanctum
- React Router
- React Hook Form
- Zod
- Zustand
- Day.js
- Rich text editor for notes and daily logs

Architecture patterns:
- Repository pattern for data access
- Service layer for business logic
- API Resource classes for output formatting
- Form Request classes for validation
- Thin controllers
- Feature-based frontend organization
- Shared component library
- Shared frontend API utilities
- Reusable backend utilities and helpers

============================================================
3. TARGET USERS
============================================================

Primary users:
- Personal productivity users
- Students
- Professionals
- Remote workers
- Developers
- Freelancers
- Small teams in future expansion

============================================================
4. CORE PRODUCT PRINCIPLES
============================================================

1. Tasks and habits must work together, not separately.
2. Every day should have a unified productivity view.
3. Dashboard should be visually clean and professional.
4. App should work well on mobile first.
5. All modules should integrate into a daily productivity engine.
6. API responses should be clean, standardized, and resource-based.
7. Folder structure should be scalable for future SaaS growth.
8. Business logic should remain in services, not controllers.
9. Database access should remain in repositories.
10. Settings must allow flexible reminder and work routine customization.

============================================================
5. SUGGESTED MONOREPO FOLDER STRUCTURE
============================================================

project-root/
├─ app/
│  ├─ Actions/
│  ├─ Console/
│  ├─ Enums/
│  ├─ Exceptions/
│  ├─ Helpers/
│  ├─ Http/
│  │  ├─ Controllers/
│  │  │  ├─ Api/
│  │  │  │  ├─ Auth/
│  │  │  │  ├─ Dashboard/
│  │  │  │  ├─ Tasks/
│  │  │  │  ├─ Habits/
│  │  │  │  ├─ Goals/
│  │  │  │  ├─ Projects/
│  │  │  │  ├─ Timeboxes/
│  │  │  │  ├─ Calendar/
│  │  │  │  ├─ Rewards/
│  │  │  │  ├─ Analytics/
│  │  │  │  ├─ Settings/
│  │  │  │  ├─ Notes/
│  │  ├─ Middleware/
│  │  ├─ Requests/
│  │  │  ├─ Auth/
│  │  │  ├─ Task/
│  │  │  ├─ Habit/
│  │  │  ├─ Goal/
│  │  │  ├─ Project/
│  │  │  ├─ Timebox/
│  │  │  ├─ Settings/
│  │  │  ├─ Note/
│  │  ├─ Resources/
│  │  │  ├─ Auth/
│  │  │  ├─ Dashboard/
│  │  │  ├─ Task/
│  │  │  ├─ Habit/
│  │  │  ├─ Goal/
│  │  │  ├─ Project/
│  │  │  ├─ Timebox/
│  │  │  ├─ Calendar/
│  │  │  ├─ Reward/
│  │  │  ├─ Analytics/
│  │  │  ├─ Settings/
│  │  │  ├─ Note/
│  ├─ Jobs/
│  ├─ Mail/
│  ├─ Models/
│  ├─ Notifications/
│  ├─ Policies/
│  ├─ Providers/
│  ├─ Repositories/
│  │  ├─ Contracts/
│  │  ├─ Eloquent/
│  ├─ Services/
│  │  ├─ Auth/
│  │  ├─ Dashboard/
│  │  ├─ Task/
│  │  ├─ Habit/
│  │  ├─ Goal/
│  │  ├─ Project/
│  │  ├─ Timebox/
│  │  ├─ Calendar/
│  │  ├─ Reward/
│  │  ├─ Analytics/
│  │  ├─ Settings/
│  │  ├─ Notification/
│  │  ├─ Note/
│  ├─ Traits/
│  └─ Utils/
├─ bootstrap/
├─ config/
├─ database/
│  ├─ factories/
│  ├─ migrations/
│  ├─ seeders/
├─ public/
├─ resources/
│  ├─ css/
│  ├─ js/
│  │  ├─ api/
│  │  ├─ app/
│  │  ├─ components/
│  │  │  ├─ common/
│  │  │  ├─ forms/
│  │  │  ├─ layout/
│  │  │  ├─ charts/
│  │  │  ├─ calendar/
│  │  │  ├─ states/
│  │  ├─ constants/
│  │  ├─ contexts/
│  │  ├─ features/
│  │  │  ├─ auth/
│  │  │  ├─ dashboard/
│  │  │  ├─ focus/
│  │  │  ├─ tasks/
│  │  │  ├─ habits/
│  │  │  ├─ goals/
│  │  │  ├─ projects/
│  │  │  ├─ timebox/
│  │  │  ├─ calendar/
│  │  │  ├─ rewards/
│  │  │  ├─ analytics/
│  │  │  ├─ settings/
│  │  │  ├─ notes/
│  │  │  ├─ daily-log/
│  │  ├─ hooks/
│  │  ├─ layouts/
│  │  ├─ lib/
│  │  ├─ pages/
│  │  ├─ routes/
│  │  ├─ stores/
│  │  ├─ styles/
│  │  ├─ types/
│  │  ├─ utils/
│  │  ├─ App.tsx
│  │  └─ main.tsx
│  └─ views/
├─ routes/
│  ├─ api.php
│  ├─ web.php
├─ storage/
├─ tests/
├─ artisan
├─ composer.json
├─ package.json
├─ vite.config.ts
└─ README.md

============================================================
6. DATABASE MODULES
============================================================

Required tables:
- users
- user_profiles
- notification_settings
- off_days
- holidays
- projects
- project_logs
- goals
- goal_items
- tasks
- task_categories
- task_recurring_rules
- habits
- habit_logs
- daily_logs
- timeboxes
- notes
- reward_transactions
- productivity_scores
- calendar_events
- email_logs
- tags
- taggables
- activity_logs

Recommended future-ready tables:
- badges
- user_badges
- attachments
- exports
- imports

============================================================
7. KEY FEATURE MODULES
============================================================

A. AUTHENTICATION
- Register
- Login
- Logout
- Forgot password
- Reset password
- Profile update
- Change password
- Optional email verification

B. DASHBOARD
- Today's tasks summary
- Today's habits summary
- Active goals
- Active projects
- Reward balance
- Productivity score
- Timebox summary
- Quick add widgets
- Weekly stats
- Recent notes
- Upcoming holidays/off-days

C. FOCUS MODE
A special page for today's work only.
Should show:
- Today's top tasks
- Today's habits
- Today's timeboxes
- Goal checklist
- Reward state
- Productivity percentage
- Quick log button

D. TASK MANAGEMENT
- CRUD
- priority
- status
- due date
- notes
- linked goal/project
- recurring rules
- estimated duration
- labels/tags
- today/upcoming/overdue filters

E. HABIT TRACKING
- good habits
- bad habits
- daily logs
- streaks
- custom weekdays
- notes on habit logs
- good/bad scoring integration

F. REWARD AND PENALTY ENGINE
- reward for completed tasks
- extra reward for priority tasks
- reward for completed good habits
- penalty for missed tasks
- penalty for bad habit occurrences
- bonus for full day completion
- transaction history

G. PRODUCTIVITY ANALYTICS
- daily score
- weekly score
- monthly score
- trend charts
- heatmap
- performance labels

H. GOAL MANAGEMENT
- create goal
- attach tasks
- attach learning items
- progress calculation
- target dates
- status tracking

I. PROJECT MANAGEMENT
- create project
- linked tasks and goals
- project progress
- project logs
- deadlines
- project notes

J. TIMEBOX PLANNER
- create daily time blocks
- assign to task/project/goal
- block status
- reorder blocks
- daily summary

K. CALENDAR MODULE
- month/week/day view
- tasks, habits, timeboxes by date
- productivity color marker
- holiday/off-day marker
- daily log marker

L. SETTINGS
- profile settings
- notification settings
- off-days and holidays
- work routine builder
- theme settings
- scoring preferences (future ready)

M. DAILY LOGS
- planned today
- completed today
- learned today
- blockers
- tomorrow focus
- reflection

N. EMAIL AUTOMATION
- start-of-day email
- end-of-day email
- custom timing
- skip off-days and holidays
- logs for sent emails

O. NOTES
- rich text notes
- optional links to task/goal/project/date
- search
- recent notes widget

============================================================
8. EXTRA FEATURES TO ADD FOR A MORE PERFECT SYSTEM
============================================================

Add these to improve the product quality:

1. Focus Mode
A dedicated distraction-free daily work screen.

2. Recurring Tasks Engine
Daily, weekly, custom weekdays.

3. Habit Auto Generation
Automatically create expected daily habit log items.

4. Productivity Heatmap
A GitHub-style heatmap on analytics/calendar.

5. Activity Log
Track important user actions for future auditing.

6. Email Log Table
Track whether start/end emails were sent or skipped.

7. Tags System
Tasks, goals, projects, notes can be tagged.

8. Quick Capture Modal
Add task, note, habit, or goal from anywhere.

9. Smart Dashboard Widgets
Allow users to reorder widgets in future version.

10. Soft Deletes
Use for tasks, goals, projects, notes.

11. Search Everywhere
Global search across tasks, habits, notes, goals, projects.

12. Export System
CSV export for tasks, habits, productivity summary later.

13. Badge System
Unlock badges based on streaks and productivity.

14. Pomodoro Ready Design
Keep architecture ready for future timer/focus sessions.

15. Notification Center
In-app notification system later.

============================================================
9. DAILY PRODUCTIVITY ENGINE
============================================================

This is the heart of the app.

For each day the system should compute:
- Total tasks assigned today
- Completed tasks today
- Missed tasks today
- Good habits expected today
- Good habits completed today
- Bad habits avoided today
- Bad habits occurred today
- Timeboxes planned today
- Timeboxes completed today
- Goal progress contribution today
- Reward points gained or lost today
- Reflection submitted or not

Suggested daily productivity formula:

Daily Productivity Score =
(Task Completion Rate x 40 percent)
+ (Good Habit Completion Rate x 20 percent)
+ (Bad Habit Avoidance Rate x 15 percent)
+ (Timebox Completion Rate x 10 percent)
+ (Goal Progress Contribution x 10 percent)
+ (Daily Reflection Completion x 5 percent)

Suggested status labels:
- 90 to 100 = Excellent
- 75 to 89 = Good
- 60 to 74 = Average
- 40 to 59 = Low
- Below 40 = Critical

============================================================
10. REWARD AND PENALTY RULES
============================================================

Starter scoring system:
- Complete normal task: +10
- Complete priority task: +15
- Complete good habit: +5
- Avoid bad habit for full day: +8
- Miss a task: -8
- Mark bad habit occurred: -5
- Complete all today's tasks: +20 bonus
- Complete all today's good habits: +15 bonus
- Submit daily reflection: +5

Keep scoring configurable later through settings.

============================================================
11. UI AND UX RULES
============================================================

Design direction:
- Professional SaaS style
- Clean, modern, spacious UI
- Mobile-first responsive
- Material UI component foundation
- Tailwind for layout and polish
- Dark/light mode support
- Reusable cards, modals, inputs, badges
- Strong empty/loading/error states

Pages should include:
- Dashboard
- Focus
- Tasks
- Habits
- Goals
- Projects
- Timebox
- Calendar
- Analytics
- Rewards
- Notes
- Settings

Settings submenu:
- Profile
- Notifications
- Off-days and holidays
- Work routine
- Theme

============================================================
12. BACKEND RULES
============================================================

Required backend principles:
- Controllers must stay thin
- Validation must use Form Requests
- Responses must use API Resources
- Data access must go into repositories
- Business logic must go into services
- Use database transactions where necessary
- Standard API response shape
- Use enums for statuses, priorities, and types where useful
- Use policies later for authorization growth
- Use queue for email sending
- Use scheduler for automated reminders

Example backend module pattern:
- Controller
- Requests
- Resources
- Repository Contract
- Eloquent Repository
- Service
- Model

============================================================
13. FRONTEND RULES
============================================================

Required frontend principles:
- Feature-based folder structure
- Shared API client
- Shared components library
- Shared utilities
- Strong typing with TypeScript
- Form handling with React Hook Form + Zod
- Global theme support
- Reusable page layout
- Feature-specific hooks
- Use state store for auth, theme, and possibly dashboard filters

Example frontend feature pattern:
feature/
- api/
- components/
- hooks/
- pages/
- types/
- utils/

============================================================
14. API RESPONSE STANDARD
============================================================

Recommended success response format:
{
  "success": true,
  "message": "Tasks fetched successfully.",
  "data": {...},
  "meta": {...}
}

Recommended validation error format:
{
  "success": false,
  "message": "Validation failed.",
  "errors": {
    "title": ["The title field is required."]
  }
}

============================================================
15. REPOSITORY PATTERN GUIDANCE
============================================================

Use repositories for:
- User
- Profile
- Task
- Habit
- Goal
- Project
- Timebox
- Reward
- NotificationSetting
- Holiday
- DailyLog
- Note

Do not over-abstract simple one-off logic.
Repository = DB access.
Service = business logic.
Resource = output formatting.
Request = validation.

============================================================
16. PHASE-BY-PHASE BUILD PLAN
============================================================

Phase 1: Monorepo foundation and architecture
Phase 2: Frontend shell and layout
Phase 3: Authentication
Phase 4: Core database schema
Phase 5: Backend base architecture with repository pattern
Phase 6: Dashboard foundation
Phase 7: Task management
Phase 8: Habit tracking
Phase 9: Reward and penalty system
Phase 10: Productivity analytics
Phase 11: Goal management
Phase 12: Project management
Phase 13: Timebox planner
Phase 14: Calendar and unified daily work view
Phase 15: Notification settings
Phase 16: Off-days and holidays
Phase 17: Work habit settings and routine builder
Phase 18: Daily log and reflection system
Phase 19: Start-of-day and end-of-day email system
Phase 20: Notes module
Phase 21: Backend and frontend utilities
Phase 22: Shared reusable component system
Phase 23: API Resource standardization
Phase 24: Production-ready cleanup

============================================================
17. MASTER CODEX INSTRUCTION
============================================================

Use this exact instruction with Codex when building each phase:

You are building a full professional productivity system as a single Laravel monorepo application.

Mandatory rules:
1. Use one Laravel 12 project only.
2. Keep React + TypeScript frontend inside resources/js.
3. Use MySQL.
4. Use Material UI + Tailwind CSS.
5. Use Laravel Sanctum for auth.
6. Use repository pattern for data access.
7. Use service classes for business logic.
8. Use Form Request classes for validation.
9. Use API Resource classes for all API responses.
10. Keep controllers thin.
11. Follow feature-based frontend organization.
12. Use reusable shared components.
13. Keep UI mobile-friendly and professional.
14. Support dark and light mode.
15. Build tasks and habits to work together on the same daily flow.
16. Keep code scalable and production-minded.
17. Prefer enums for statuses, types, and priorities.
18. Use clean naming conventions.
19. Add comments only where useful, not excessive.
20. Generate code in a way that can run locally on PHP 8.2 and MySQL.

Whenever generating a module:
- create migration if needed
- create model
- create repository contract and implementation
- create service
- create requests
- create API resources
- create controller
- add routes
- create frontend feature folder
- create frontend pages/components/hooks/api/types/utils if relevant
- keep consistency with the project architecture

============================================================
18. PHASE PROMPTS
============================================================

PHASE 1 PROMPT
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

Generate:
1. full folder structure for backend and frontend
2. package installation commands
3. Laravel + React + Vite integration approach
4. repository pattern structure
5. API Resource usage strategy
6. coding conventions
7. sample route organization
8. environment setup for MySQL and mail
9. architecture explanation

PHASE 2 PROMPT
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
3. router structure
4. public and private layouts
5. sidebar menu structure
6. top navbar
7. theme provider setup
8. shared UI component architecture
9. API utility setup

PHASE 3 PROMPT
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

PHASE 4 PROMPT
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

PHASE 5 PROMPT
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

PHASE 6 PROMPT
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

PHASE 7 PROMPT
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
- recurring task support
- tags support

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

PHASE 8 PROMPT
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
- auto-generation of expected daily logs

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

PHASE 9 PROMPT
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

PHASE 10 PROMPT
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
- productivity heatmap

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

PHASE 11 PROMPT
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

PHASE 12 PROMPT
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

PHASE 13 PROMPT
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

PHASE 14 PROMPT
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

PHASE 15 PROMPT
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

PHASE 16 PROMPT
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

PHASE 17 PROMPT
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

PHASE 18 PROMPT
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

PHASE 19 PROMPT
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

PHASE 20 PROMPT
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

PHASE 21 PROMPT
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

PHASE 22 PROMPT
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

PHASE 23 PROMPT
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
3. examples for TaskResource, HabitResource, GoalResource, ProjectResource
4. collection and pagination examples
5. response format conventions

PHASE 24 PROMPT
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

============================================================
19. IDEAL DEVELOPMENT ORDER
============================================================

Best full order:
1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7 -> 8 -> 9 -> 10 -> 11 -> 12 -> 13 -> 14 -> 15 -> 16 -> 17 -> 18 -> 19 -> 20 -> 21 -> 22 -> 23 -> 24

Fast MVP order:
1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7 -> 8 -> 9 -> 10 -> 13 -> 14 -> 15 -> 16 -> 18 -> 19

============================================================
20. FINAL RECOMMENDATION
============================================================

The app will feel most professional if everything revolves around one central concept:
Daily productivity.

That means on any given date, the system should unify:
- tasks
- habits
- timeboxes
- rewards
- score
- reflection
- reminders

This makes the product coherent, useful, and much stronger than separate disconnected modules.
