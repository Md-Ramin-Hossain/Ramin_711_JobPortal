
# NextGen Jobs – Job Portal & Recruitment Management System

**NextGen Jobs** is a web-based job portal and recruitment management system developed using Python and Django. It provides a platform where job seekers can explore job opportunities and apply for jobs, while recruiters can publish job vacancies and manage applications.

The system also includes an administrative dashboard for managing users, job categories, job posts, and applications.

---

## Project Overview

NextGen Jobs aims to simplify the recruitment process by connecting job seekers and recruiters through a centralized web application.

### User Roles

- **Job Seeker:** Create profiles, browse jobs, and apply for suitable positions.
- **Recruiter:** Create company profiles, publish job vacancies, and manage applicants.
- **Administrator:** Manage users, job categories, job posts, and applications.

---

## Features

### Authentication & User Management
- User registration and login
- Role-based authentication
- Google authentication
- Separate dashboards for different user roles
- User profile management

### Job Seeker
- Create and update personal profiles
- Browse available job opportunities
- Search and filter jobs
- Apply for jobs
- Track application status
- View recommended jobs based on skills

### Recruiter
- Create and manage company profiles
- Post new job vacancies
- Update and delete job posts
- View applicants
- Manage application statuses
- Track recruitment activities

### Admin Dashboard
- Administrative dashboard with statistics
- User management
- Job category management
- Job management
- Application management

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Django | Web framework |
| SQLite | Database |
| HTML5 | Web structure |
| CSS3 | Styling |
| JavaScript | Frontend interactions |
| Bootstrap 5 | Responsive UI |
| Bootstrap Icons | Icons |
| Font Awesome | Icons |
| Chart.js | Dashboard charts |
| Django Allauth | Authentication |

---

## Project Structure

```text
NextGen-Jobs/
│
├── accounts/
├── jobs/
├── applications/
├── recruiters/
├── seekers/
├── dashboard/
│
├── master/
│   ├── templates/
│   └── static/
│
├── media/
├── static/
├── templates/
│
├── manage.py
├── requirements.txt
├── .gitignore
└── README.md
```

*Note: The structure above is illustrative. Actual folders may vary depending on your Django app configuration.*

---

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/NextGen-Jobs.git
```

### 2. Navigate to the Project Directory

```bash
cd NextGen-Jobs
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure Environment Variables

Create a `.env` file and configure your required environment variables, including Django's secret key and database settings.

Do not upload your `.env` file to GitHub.

### 7. Apply Database Migrations

```bash
python manage.py migrate
```

### 8. Create an Administrator Account

```bash
python manage.py createsuperuser
```

### 9. Run the Development Server

```bash
python manage.py runserver
```

Open your browser and visit:

```text
http://127.0.0.1:8000/
```

---

## Screenshots

Add screenshots of your application here.

Suggested screenshots:

- Homepage
- Job Listing Page
- Job Details Page
- Job Seeker Dashboard
- Recruiter Dashboard
- Admin Dashboard
- User Management
- Job Management
- Application Management

Example:

```markdown
![Homepage](screenshots/homepage.png)
```

---

## Future Improvements

- Advanced job recommendation system
- Email notifications for application updates
- Resume upload and management
- Advanced recruitment analytics
- Additional social login providers
- Improved search and filtering

---

## Developer

**Md. Ramin Hossain**

Project: NextGen Jobs – A Web-Based Job Portal and Recruitment Management System

Institution: Northern University Bangladesh

Course: CSE 4389 – Field Work (Industrial Training)

---

## License

This project was developed for academic and educational purposes.
