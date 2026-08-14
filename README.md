# 🏥 Doctor Appointment System

A Django-based web application designed to simplify doctor registration, patient appointment booking, and basic patient management.

The system provides separate workflows for doctors and patients, allowing patients to book appointments with registered doctors while doctors can log in and view their associated patient information.

---

## 🚀 Project Overview

The Doctor Appointment System provides a simple web-based platform for managing doctor and patient interactions.

### Main Workflow

```text
                    ┌──────────────────────────┐
                    │   Doctor Appointment     │
                    │        System            │
                    └────────────┬─────────────┘
                                 │
              ┌──────────────────┴──────────────────┐
              │                                     │
              ▼                                     ▼
       ┌──────────────┐                      ┌──────────────┐
       │    Patient   │                      │    Doctor    │
       │    Workflow  │                      │   Workflow   │
       └──────┬───────┘                      └──────┬───────┘
              │                                     │
              ▼                                     ▼
       Book Appointment                       Register / Login
              │                                     │
              ▼                                     ▼
       Select Doctor                         Doctor Dashboard
              │                                     │
              ▼                                     ▼
       Submit Patient Details                 View Patients
```

---

## ✨ Features

### 👤 Patient Features

- View the Doctor Appointment System home page
- Book an appointment
- Enter patient information
- Select a registered doctor
- Submit appointment details
- Provide personal and contact information

### 👨‍⚕️ Doctor Features

- Doctor registration
- Doctor login
- Doctor dashboard
- View logged-in doctor's information
- View associated patients
- Logout functionality

### 📋 Patient Information

The appointment form collects:

- Patient name
- Age
- Email
- Address
- Pincode
- Gender
- Date of birth
- Selected doctor

---

## 🛠️ Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Python |
| Backend Framework | Django |
| Frontend | HTML, CSS, Bootstrap, JavaScript |
| Database | SQLite |
| Configuration | python-dotenv |
| Version Control | Git & GitHub |

---

## 🏗️ Application Architecture

```text
                         ┌──────────────────────┐
                         │     Web Browser      │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │   Django Application │
                         │       Backend        │
                         └──────────┬───────────┘
                                    │
                    ┌───────────────┴───────────────┐
                    │                               │
                    ▼                               ▼
             ┌──────────────┐               ┌──────────────┐
             │    Views     │               │    Models    │
             │   myapp/     │               │   myapp/     │
             └──────┬───────┘               └──────┬───────┘
                    │                              │
                    ▼                              ▼
             ┌──────────────┐               ┌──────────────┐
             │   Templates  │               │    SQLite    │
             │     HTML     │               │   Database   │
             └──────────────┘               └──────────────┘
```

---

## 🔄 Application Workflow

### 👤 Patient Workflow

```text
Home Page
    │
    ▼
Book an Appointment
    │
    ▼
Patient Registration Form
    │
    ▼
Enter Patient Details
    │
    ▼
Select Doctor
    │
    ▼
Submit Appointment
```

### 👨‍⚕️ Doctor Workflow

```text
Home Page
    │
    ▼
Doctor Registration / Login
    │
    ▼
Doctor Dashboard
    │
    ▼
View Associated Patients
    │
    ▼
Logout
```

---

## 📂 Project Structure

```text
Doctor_Appointment_System/
│
├── docavail/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── myapp/
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── urls.py
│   ├── views.py
│   ├── tests.py
│   └── migrations/
│       ├── 0001_initial.py
│       ├── 0002_alter_registration_dep_alter_registration_email_and_more.py
│       ├── 0003_rename_patients_patient.py
│       ├── 0004_rename_patient_patients.py
│       └── __init__.py
│
├── templates/
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── ureg.html
│   └── dhome.html
│
├── manage.py
├── requirements.txt
├── .gitignore
└── README.md
```

---

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Sharath-SP/Doctor_Appointment_System.git
cd Doctor_Appointment_System
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate the virtual environment on Windows:

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the Django secret key

Create a `.env` file in the project root:

```text
DJANGO_SECRET_KEY=your-secret-key
```

The `.env` file is excluded from Git using `.gitignore`.

### 5. Apply database migrations

The local SQLite database is intentionally not included in the repository.

Create a new database using:

```bash
python manage.py migrate
```

### 6. Start the development server

```bash
python manage.py runserver
```

Open the application in your browser:

```text
http://127.0.0.1:8000/
```

---

## 🔐 Security Considerations

The project keeps sensitive and local development files outside the Git repository.

The following files are ignored:

```text
.env
db.sqlite3
__pycache__/
*.pyc
.venv/
venv/
env/
.vscode/
.idea/
```

The Django `SECRET_KEY` is loaded from the `.env` file rather than being stored directly in the source code.

> **Note:** This project was developed as an academic/learning project. The authentication implementation can be further improved for production use by adopting Django's built-in authentication system and secure password hashing.

---

## 🔮 Future Enhancements

Potential improvements include:

- 🔐 Secure password hashing using Django's authentication framework
- 📧 Email or SMS appointment notifications
- 🕐 Doctor availability and time-slot management
- 📅 Appointment history
- ❌ Appointment cancellation and rescheduling
- 👤 Improved patient dashboard
- 👨‍⚕️ Doctor profile management
- 🔑 Role-based access control
- 🗄️ Migration to a production database such as PostgreSQL
- ☁️ Cloud deployment
- 📱 Responsive mobile-friendly interface

---

## 🎓 Project Highlights

This project demonstrates practical experience with:

- Django web application development
- URL routing and view handling
- Django models and database relationships
- CRUD-style data handling
- HTML template rendering
- Form processing
- Session-based login handling
- SQLite database integration
- Environment-based configuration
- Git and GitHub version control

---

## 👨‍💻 Developer

**Sharath P**

GitHub: [Sharath-SP](https://github.com/Sharath-SP)

---

## 📄 License

This project was developed for educational and academic purposes.