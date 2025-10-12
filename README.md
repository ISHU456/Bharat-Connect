# Bharat Connect

Bharat Connect is a comprehensive social media platform built with Django. It aims to connect users across India, enabling them to share posts, follow others, and interact in a secure and user-friendly environment. The project includes robust user authentication, profile management, post creation, and an admin dashboard for moderation.

**Developed by Ishu Anand Malviya**  
**Contact:** ishuanand1974@gmail.com

---

## Table of Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [Technologies Used](#technologies-used)
- [Project Structure](#project-structure)
- [Installation & Setup](#installation--setup)
- [Usage](#usage)
- [API Endpoints](#api-endpoints)
- [Admin Dashboard](#admin-dashboard)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

---

## Features

- **User Authentication:** Secure registration, login, and logout.
- **Profile Management:** Users can create and edit their profiles, including uploading profile pictures.
- **Post Creation:** Users can create, edit, and delete posts with text and images.
- **Social Interactions:** Like and comment on posts, follow/unfollow other users.
- **Personalized Feed:** View posts from followed users in a news feed.
- **Admin Dashboard:** Manage users, posts, and moderate content.
- **Responsive Design:** Works well on desktop and mobile devices.
- **Image Uploads:** Users can upload images with their posts and profiles.

---

## Screenshots

Below are some screenshots of Bharat Connect. All images are stored in the `static/favicon` directory.

![Homepage](static/favicon/d1.png)

![Homepage](static/favicon/d2.png)
![Homepage](static/favicon/d3.png)
![Homepage](static/favicon/d4.png)
![Homepage](static/favicon/d5.png)
![Homepage](static/favicon/d6.png)
![Homepage](static/favicon/d7.png)
![Homepage](static/favicon/d8.png)
![Homepage](static/favicon/d9.png)
![Homepage](static/favicon/d10.png)
![Homepage](static/favicon/d11.png)
![Homepage](static/favicon/d12.png)
![Homepage](static/favicon/d13.png)
![Homepage](static/favicon/d14.png)


## Technologies Used

- **Backend:** Django, Django REST Framework
- **Database:** SQLite (default, easily switchable to PostgreSQL)
- **Frontend:** Django Templates (Bootstrap for styling)
- **Authentication:** Django's built-in authentication system
- **Image Handling:** Django's media file management
- **Other:** Pillow (for image processing), crispy-forms (for better forms)

---

## Project Structure

```
BharatConnect/
├── bharatconnect/      # Django project settings
├── social/             # Main app for social features
│   ├── migrations/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   └── ...
├── templates/          # HTML templates
│   ├── registration/
│   ├── social/
│   └── ...
├── static/             # Static files (CSS, JS, images)
│   └── favicon/        # Screenshots and favicon images
├── media/              # Uploaded images
├── manage.py
├── requirements.txt
├── README.md
└── ...
```

---

## Installation & Setup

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

### 3. Configure Settings

- Open `bharatconnect/settings.py`
- Set `DEBUG = True` for development
- Configure `ALLOWED_HOSTS`, `STATIC_URL`, `MEDIA_URL`, and database settings as needed

### 4. Apply Migrations

```bash
python manage.py migrate
```

### 5. Create Superuser

```bash
python manage.py createsuperuser
```

### 6. Collect Static Files

```bash
python manage.py collectstatic
```

### 7. Run the Development Server

```bash
python manage.py runserver
```

---

## Usage

- Visit `http://127.0.0.1:8000/` for the main site.
- Register a new user or log in.
- Create posts, follow users, and interact with the community.
- Access the admin dashboard at `http://127.0.0.1:8000/admin/` for moderation.

---

## API Endpoints

If you use Django REST Framework, typical endpoints might include:

- `api/auth/` – User authentication
- `api/users/` – User profiles
- `api/posts/` – CRUD operations for posts
- `api/feed/` – Personalized news feed

*Refer to your `urls.py` for exact endpoints.*

---

## Admin Dashboard

- **User Management:** View, edit, and delete users.
- **Post Moderation:** Remove inappropriate content.
- **Site Analytics:** Track user activity (if implemented).

---

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository.
2. Create your feature branch (`git checkout -b feature/AmazingFeature`).
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the branch (`git push origin feature/AmazingFeature`).
5. Open a pull request.

---

## License

This project is licensed under the MIT License.

---

## Contact

Developed and maintained by **Ishu Anand Malviya**  
Email: [ishuanand1974@gmail.com](mailto:ishuanand1974@gmail.com)

---

## Acknowledgements

- Django documentation: https://docs.djangoproject.com/
- Bootstrap: https://getbootstrap.com/
- Pillow: https://python-pillow.org/
