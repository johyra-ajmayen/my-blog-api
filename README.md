# Blog REST API

A REST API for a blog, built with Django and Django REST Framework. It supports
users, posts, categories, tags and comments, uses JWT authentication, and includes
interactive API documentation with Swagger.

## Features

- CRUD endpoints for posts, categories, tags and comments under `/api/`
- JWT authentication: `/api/token/` and `/api/token/refresh/`
- Read access for everyone; creating and editing require a signed-in user
- Swagger documentation at `/swagger/`

## Technologies

Python, Django, Django REST Framework, Simple JWT, drf-yasg, SQLite

## Running locally

```bash
pip install django djangorestframework djangorestframework-simplejwt drf-yasg
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Set the `DJANGO_SECRET_KEY` environment variable to a long random value for any
shared or deployed setup.

## Screenshots

<img width="1920" height="1080" alt="Screenshot (8)" src="https://github.com/user-attachments/assets/223d912d-ab74-4f45-ba67-2e176756f857" />
<img width="1920" height="1080" alt="Screenshot (9)" src="https://github.com/user-attachments/assets/7a06f0a3-7f41-4fc5-9d55-114472640918" />
<img width="1920" height="1080" alt="Screenshot (10)" src="https://github.com/user-attachments/assets/7de8fc7b-6530-46bd-b9e3-0edcfce5378f" />
<img width="1920" height="1080" alt="Screenshot (11)" src="https://github.com/user-attachments/assets/2f99e586-b5d8-43e6-b8ae-9814e922e62d" />
<img width="1920" height="1080" alt="Screenshot (12)" src="https://github.com/user-attachments/assets/29799c90-0489-4c99-9499-2383accd2b76" />
<img width="1920" height="1080" alt="Screenshot (13)" src="https://github.com/user-attachments/assets/0a7f4202-4692-4362-991e-ae674e75dd80" />
<img width="1920" height="1080" alt="Screenshot (14)" src="https://github.com/user-attachments/assets/4098a522-73aa-49ea-a184-35044bc71ec1" />
<img width="1920" height="1080" alt="Screenshot (15)" src="https://github.com/user-attachments/assets/61dadbc4-aa12-46f1-812d-61b80fd7b0e5" />
<img width="1920" height="1080" alt="Screenshot (16)" src="https://github.com/user-attachments/assets/38884162-e54a-45c8-9bf4-bcc13ed412f0" />
