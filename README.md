# CrewConnect – Employee Management System

CrewConnect is a web-based Employee Management System built using **Python and Django**. It helps organizations manage employee information, departments, designations, and leave requests through separate HR and employee interfaces.

The application provides HR administrators with tools to manage employee records and leave approvals, while employees can access their profiles, apply for leave, track leave applications, and view the leave calendar.

## Features

### HR Management
- HR administrator login and authentication.
- Dashboard for HR management.
- Add, view, update, and deactivate employee records.
- Manage employee departments and designations.
- Store employee details such as employee ID, name, email, phone number, joining date, salary, and employment type.
- Create employee login accounts.
- Send password setup links to employees through email.
- View and manage employee leave applications.
- Approve or reject leave requests.

### Employee Management
- Secure employee login.
- Employee dashboard.
- View personal profile and employment information.
- Apply for earned leave and sick leave.
- View submitted leave applications.
- Track leave application status:
  - Pending
  - Approved
  - Rejected
- View leave applications in a calendar.

### Additional Features
- Role-based navigation for HR and employees.
- Django authentication and authorization.
- Database relationships using Django ORM.
- Email notifications for employee account setup.
- Responsive interface using Bootstrap.

## Technologies Used

| Category | Technology |
|---|---|
| Backend | Python, Django |
| Frontend | HTML, CSS, Bootstrap |
| Database | MySQL |
| Authentication | Django Authentication |
| Email | Gmail SMTP |
| Icons | Bootstrap Icons |
| Version Control | Git, GitHub |

## Project Structure

```text
crew_connect/
│
├── CrewConnect/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── employee/
│   ├── migrations/
│   ├── views.py
│   ├── urls.py
│   └── models.py
│
├── hr/
│   ├── migrations/
│   ├── views.py
│   ├── urls.py
│   ├── models.py
│   └── admin.py
│
├── static/
│   └── css/
│
├── templates/
│
├── manage.py
└── README.md
```

## Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/Chandu378/crew_connect.git
```

### 2. Navigate to the Project Directory

```bash
cd crew_connect
```

### 3. Create a Virtual Environment

```bash
python3 -m venv venv
```

### 4. Activate the Virtual Environment

**macOS / Linux**

```bash
source venv/bin/activate
```

**Windows**

```bash
venv\Scripts\activate
```

### 5. Install Dependencies

Install Django and the MySQL database driver:

```bash
pip install django mysqlclient
```

If a `requirements.txt` file is added to the repository, install dependencies using:

```bash
pip install -r requirements.txt
```

### 6. Configure MySQL Database

Create a database in MySQL:

```sql
CREATE DATABASE crewconnect;
```

Configure the database credentials in `CrewConnect/settings.py`:

```python
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.mysql",
        "NAME": "crewconnect",
        "USER": "root",
        "PASSWORD": "your_mysql_password",
        "HOST": "localhost",
        "PORT": "3306",
    }
}
```

Replace the database username and password with your local MySQL credentials.

### 7. Apply Database Migrations

```bash
python3 manage.py makemigrations
python3 manage.py migrate
```

### 8. Create an Admin Account

```bash
python3 manage.py createsuperuser
```

Follow the instructions to create your Django superuser account.

### 9. Configure Email Settings

CrewConnect uses Gmail SMTP to send employee password setup links.

Configure your Gmail SMTP credentials in `settings.py`. Use a Gmail App Password instead of your regular Gmail password.

**Important:** Keep email credentials and database passwords private. Do not commit them to GitHub.

### 10. Run the Development Server

```bash
python3 manage.py runserver
```

Open the application in your browser:

```text
http://127.0.0.1:8000/
```

## Application Workflow

1. HR administrator logs in to the application.
2. HR creates employee records and assigns departments and designations.
3. The system creates an employee login account.
4. The employee receives an email containing a password setup link.
5. The employee sets a password and logs in.
6. Employees can view their profile and apply for leave.
7. HR reviews leave applications and approves or rejects them.
8. Employees can track their leave status through the application and leave calendar.

## Future Enhancements

- Leave balance management.
- Payroll management.
- Employee attendance tracking.
- Advanced HR analytics and reporting.
- Automated email notifications for leave status changes.
- Role and permission management.

## Author

**Chandana Bollini**

GitHub: https://github.com/Chandu378

## Repository

[CrewConnect – GitHub Repository](https://github.com/Chandu378/crew_connect)

---

*CrewConnect – Simplifying Employee and HR Management.*
