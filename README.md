🔗 Live Site: https://myportfolio-evum.onrender.com

A fully dynamic, self-hosted personal portfolio and content management system (CMS) built from scratch. It features a custom admin dashboard for managing projects, experience, skills, and blog posts, backed by a cloud PostgreSQL database and object storage.

![Portfolio Screenshot](assets/frontpage.png)

🏗️ Architecture & Stack

This project is built as a monolithic full-stack application, fully containerized for production:

Backend: Python 3.11, Flask 3, SQLAlchemy, Flask-Migrate (Alembic), Flask-Login
Database: PostgreSQL (Hosted on Neon Serverless Postgres)
File Storage: Cloudflare R2 (S3-compatible object storage via boto3)
Frontend: Vanilla HTML5, Jinja2 Templating, Custom CSS (White + Green theme)
Deployment: Docker, Gunicorn, Render
Security: Passwords hashed via Werkzeug, CSRF protection via Flask-WTF
✨ Core Features

Custom Admin CMS: A secure, login-protected dashboard to create, read, update, and delete all portfolio content without touching code.
Dynamic Experience Timeline: A dedicated, automated timeline showcasing professional work and independent projects.
Cloud Object Storage: File uploads (profile photos, CVs, project thumbnails) are securely routed to Cloudflare R2, keeping the app server stateless and lightweight.
Markdown-Supported Blog: A fully functional blogging engine with unique slugs and cover images.
Contact Inbox: A built-in messaging system to receive and manage inquiries directly from the site.
Fully Self-Hosted: Zero reliance on third-party CMS platforms like WordPress or Webflow.
📁 Project Structure

text
├── app/
│   ├── models.py        # SQLAlchemy Database Models (User, Project, Experience, etc.)
│   ├── storage.py       # Cloudflare R2 upload/delete logic
│   ├── routes/
│   │   ├── admin.py     # CRUD routes for the Admin Dashboard
│   │   └── public.py    # Public-facing routes
│   ├── static/          # CSS, JS, and local fallback images
│   └── templates/       # Jinja2 HTML templates
├── migrations/          # Alembic database migration scripts
├── Dockerfile           # Production container definition
├── requirements.txt     # Python dependencies
└── wsgi.py              # App entry point for Gunicorn
🚀 Local Development

1. Clone & Setup

bash
git clone https://github.com/NeuralBishal/Portfolio.git
cd Portfolio
python -m venv venv
source venv/bin/activate  # On Windows use `venv\Scripts\activate`
pip install -r requirements.txt
2. Environment Variables

Create a .env file in the root directory (use .env.example as a template if available):

env
FLASK_ENV=development
SECRET_KEY=your-dev-secret-key

# Neon Database URL
DATABASE_URL=postgresql://user:password@host/dbname?sslmode=require

# Admin Credentials (Generate hash using werkzeug)
ADMIN_USERNAME=admin
ADMIN_PASSWORD_HASH=scrypt:32768:8:1$...

# Storage Configuration (local or r2)
STORAGE_BACKEND=r2 
R2_ACCOUNT_ID=your_account_id
R2_ACCESS_KEY_ID=your_access_key
R2_SECRET_ACCESS_KEY=your_secret_key
R2_BUCKET_NAME=your_bucket_name
R2_PUBLIC_URL=https://pub-xxx.r2.dev
3. Initialize Database & Run

bash
export FLASK_APP=wsgi.py
flask db upgrade
flask run
Visit http://localhost:5000 and http://localhost:5000/admin.

🐳 Docker Deployment

To build and run the exact production environment locally:

bash
docker build -t portfolio .
docker run -p 5000:5000 --env-file .env portfolio
