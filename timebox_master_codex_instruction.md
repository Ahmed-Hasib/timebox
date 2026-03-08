TIMEBOX PRODUCTIVITY APP — CODEX PHASE PROMPTS
Use ONE phase at a time. Paste into Codex, review code, then move to next phase.

-------------------------------------------------
PHASE 1 — MONOREPO PROJECT SETUP
-------------------------------------------------
Create a Laravel 12 monorepo productivity application.

Requirements:
- PHP 8.2
- MySQL
- React + TypeScript inside resources/js
- Vite build system
- Material UI + Tailwind CSS
- Laravel Sanctum
- React Router
- Zustand state management

Architecture:
Single Laravel project containing both backend API and React frontend.

Backend rules:
- Repository pattern
- Service layer
- Form Request validation
- API Resource responses

Frontend rules:
- Feature based folder structure
- Mobile responsive
- Dark/light theme

Generate:
- folder structure
- installation commands
- vite setup
- react setup
- tailwind setup
- sanctum setup


-------------------------------------------------
PHASE 2 — APPLICATION LAYOUT
-------------------------------------------------
Create the frontend shell.

Requirements:
- sidebar navigation
- top navbar
- theme toggle
- protected routes
- public routes
- reusable layout

Generate:
- App.tsx
- router
- sidebar
- navbar
- theme provider
- api client


-------------------------------------------------
PHASE 3 — AUTHENTICATION SYSTEM
-------------------------------------------------
Implement authentication.

Features:
- register
- login
- logout
- forgot password
- reset password
- profile update
- change password

Backend:
- sanctum
- repository pattern
- service layer

Frontend:
- auth pages
- protected routes
- auth store


-------------------------------------------------
PHASE 4 — DATABASE SCHEMA
-------------------------------------------------
Create migrations for:

users
profiles
tasks
task_categories
habits
habit_logs
goals
projects
timeboxes
daily_logs
reward_transactions
productivity_scores
notifications
holidays
off_days
notes

Include:
- foreign keys
- indexes
- soft deletes


-------------------------------------------------
PHASE 5 — BACKEND ARCHITECTURE
-------------------------------------------------
Implement backend base structure.

Create:
- BaseRepository
- Repository interfaces
- Eloquent repositories
- Service layer
- API resource pattern
- response helpers

Example module: Task


-------------------------------------------------
PHASE 6 — DASHBOARD
-------------------------------------------------
Build dashboard showing:

- today tasks
- today habits
- reward points
- productivity score
- active goals
- active projects
- weekly stats

Create React dashboard widgets.


-------------------------------------------------
PHASE 7 — TASK MANAGEMENT
-------------------------------------------------
Task features:

create task
update task
delete task
mark complete
priority
due date
categories
goal relation
project relation
search
filter

Generate backend API and React UI.


-------------------------------------------------
PHASE 8 — HABIT TRACKING
-------------------------------------------------
Habit features:

good habits
bad habits
daily logs
habit streak
habit notes
frequency rules

Create:
habit tracker UI
habit logging API


-------------------------------------------------
PHASE 9 — REWARD SYSTEM
-------------------------------------------------
Points rules:

task complete +10
priority task +15
good habit +5
miss task -8
bad habit -5

Create reward transaction system.


-------------------------------------------------
PHASE 10 — PRODUCTIVITY ANALYTICS
-------------------------------------------------
Calculate productivity score from:

tasks
habits
goals
timeboxes

Create analytics charts and score logic.


-------------------------------------------------
PHASE 11 — GOAL MANAGEMENT
-------------------------------------------------
Goals:

create goals
attach tasks
target date
progress
status

Generate API and UI.


-------------------------------------------------
PHASE 12 — PROJECT MANAGEMENT
-------------------------------------------------
Projects:

title
description
deadline
priority
linked tasks
linked goals

Create project detail dashboard.


-------------------------------------------------
PHASE 13 — TIMEBOX PLANNER
-------------------------------------------------
Daily planner with time blocks.

Fields:
title
start time
end time
date
task relation

Create planner UI.


-------------------------------------------------
PHASE 14 — CALENDAR VIEW
-------------------------------------------------
Calendar showing:

tasks
habits
timeboxes
holidays
productivity score

Create month and week view.


-------------------------------------------------
PHASE 15 — NOTIFICATION SETTINGS
-------------------------------------------------
Settings:

start day email
end day email
email time
timezone

Create settings UI and backend.


-------------------------------------------------
PHASE 16 — OFF DAYS & HOLIDAYS
-------------------------------------------------
Users can configure:

weekly off days
custom holidays


-------------------------------------------------
PHASE 17 — WORK HABIT SETTINGS
-------------------------------------------------
User routine builder:

daily habits
default goals
work routine


-------------------------------------------------
PHASE 18 — DAILY REFLECTION LOG
-------------------------------------------------
Daily log:

what planned
what completed
what learned
blockers
tomorrow focus


-------------------------------------------------
PHASE 19 — EMAIL AUTOMATION
-------------------------------------------------
Automated:

start-of-day email
end-of-day email

Use:
Laravel scheduler
queues
mailables


-------------------------------------------------
PHASE 20 — NOTES SYSTEM
-------------------------------------------------
Rich text notes with optional links to:

tasks
goals
projects


-------------------------------------------------
PHASE 21 — UTILITIES
-------------------------------------------------
Add helpers:

API helper
date helper
productivity helper


-------------------------------------------------
PHASE 22 — SHARED COMPONENT SYSTEM
-------------------------------------------------
Reusable components:

buttons
cards
inputs
modals
status badges


-------------------------------------------------
PHASE 23 — API RESOURCES STANDARDIZATION
-------------------------------------------------
Refactor API responses using Resource classes.


-------------------------------------------------
PHASE 24 — PRODUCTION CLEANUP
-------------------------------------------------
Add:

seeders
factories
logging
queue setup
scheduler setup
README