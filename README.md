# Task Manager

## Project Summary
Task Manager is a full-stack web application that allows users to register an account 
and manage their personal tasks. Each user can create, view, edit, and delete their own 
tasks. The application ensures that users can only access their own data through secure 
authentication and user-scoped data management.

## Quick Start

### Requirements
- Python 3.12+
- pip

### Setup Instructions
1. Clone the repository:
   git clone <your-repo-url>
   cd project

2. Create and activate virtual environment:
   python -m venv venv
   venv\Scripts\activate

3. Install dependencies:
   pip install flask flask-sqlalchemy flask-login

4. Run the application:
   python app.py

5. Open your browser and go to:
   http://127.0.0.1:5000

## Features
- **User Registration** - Create a new account with username and password
- **User Login/Logout** - Secure login with hashed passwords
- **Create Tasks** - Add tasks with a title, description and due date
- **View Tasks** - See all your tasks on the dashboard
- **Edit Tasks** - Update task details and mark tasks as complete
- **Delete Tasks** - Remove tasks you no longer need
- **Due Dates** - Set due dates on tasks to stay organized
- **Responsive Design** - Works on both desktop and mobile

## Technology Stack
- **Backend:** Python 3.12, Flask 3.x
- **Frontend:** HTML5, CSS3, Jinja2 Templates
- **Database:** SQLite, Flask-SQLAlchemy
- **Authentication:** Flask-Login, Werkzeug

## Screenshots

### Login Page
![Login Page](docs/screenshots/pic1.png)

### Tasks Dashboard
![Tasks Dashboard](docs/screenshots/pic2.png)

### New Task Page
![New Task Page](docs/screenshots/pic3.png)

### Edit Task Page
![Edit Task Page](docs/screenshots/pic4.png)

### Register Page
![Register Page](docs/screenshots/pic5.png)

### Empty Tasks Page
![Empty Tasks Page](docs/screenshots/pic6.png)

### Delete Confirmation
![Delete Confirmation](docs/screenshots/pic7.png)

## Known Limitations
- No password reset functionality
- No task priority levels
- SQLite is used instead of a production database