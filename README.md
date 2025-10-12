# Bharat Connect

Bharat Connect is a Django-based social media platform designed to connect users across India. It features user authentication, profile management, posting, following, and an admin dashboard for content moderation.

## Features

- User registration, login, and logout
- Profile creation and editing
- Create, edit, and delete posts
- Like and comment on posts
- Follow and unfollow users
- Personalized news feed
- Admin dashboard for managing users and posts

## Technologies Used

- **Backend:** Django, Django REST Framework
- **Database:** SQLite (default, can be changed to PostgreSQL)
- **Frontend:** Django templates (or React if integrated)
- **Styling:** Bootstrap (or your chosen CSS framework)

## Project Structure

```
BharatConnect/
├── bharatconnect/      # Django project settings
├── social/             # Main app for social features
├── templates/          # HTML templates
├── static/             # Static files (CSS, JS, images)
├── manage.py
├── requirements.txt
└── README.md
```

## Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/BharatConnect.git
cd BharatConnect
```

### 2. Create Virtual Environment and Install Dependencies

```bash
python -m venv venv
venv\Scripts\activate  # On Windows
pip install -r requirements.txt
```

### 3. Apply Migrations

```bash
python manage.py migrate
```

### 4. Create Superuser

```bash
python manage.py createsuperuser
```

### 5. Collect Static Files

```bash
python manage.py collectstatic
```

### 6. Run the Development Server

```bash
python manage.py runserver
```

## Usage

- Visit `http://127.0.0.1:8000/` for the main site.
- Visit `http://127.0.0.1:8000/admin/` for the admin dashboard.

## Admin Dashboard

- Manage users and posts
- Moderate content

## Contributing

Contributions are welcome! Please open an issue or submit a pull request.

## License

MIT License

## Contact

For support, contact [your-email@example.com](mailto:your-email@example.com).
