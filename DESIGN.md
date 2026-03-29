# DESIGN.md

## Domain and Motivation
A Personal Task Manager that allows users to create, manage, and track their daily tasks. 
The goal is to help users stay organized by providing a simple and intuitive interface 
to manage their personal to-do lists securely.

## Technology Stack
- **Backend:** Python with Flask framework
- **Frontend:** HTML with Jinja2 templates and minimal CSS
- **Database:** SQLite with Flask-SQLAlchemy ORM

## Core Features
1. **User Registration** - Users can create a new account with a username and password
2. **User Login/Logout** - Secure authentication with hashed passwords
3. **Create Tasks** - Users can add new tasks with a title and description
4. **View Tasks** - Users see only their own tasks on the main dashboard
5. **Edit Tasks** - Users can update task details and mark tasks as completed
6. **Delete Tasks** - Users can permanently remove tasks they no longer need

## Data Model

### User
| Field    | Type    | Description                  |
|----------|---------|------------------------------|
| id       | Integer | Primary key                  |
| username | String  | Unique username              |
| password | String  | Hashed password              |

### Task
| Field       | Type    | Description                        |
|-------------|---------|------------------------------------|
| id          | Integer | Primary key                        |
| title       | String  | Task title                         |
| description | String  | Optional task description          |
| done        | Boolean | Completion status (default: False) |
| user_id     | Integer | Foreign key linking task to user   |

### Relationships
- One **User** can have many **Tasks**
- Each **Task** belongs to exactly one **User**