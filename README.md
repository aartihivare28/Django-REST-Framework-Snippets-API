Django REST Framework Snippets API

A RESTful API built with Django and Django REST Framework by following the official Django REST Framework tutorial. This project demonstrates how to build secure, scalable REST APIs using serializers, generic views, viewsets, routers, authentication, permissions, and browsable APIs.

Features
RESTful CRUD API for code snippets
User authentication
User registration and ownership of snippets
Model Serializers
Hyperlinked Serializers
Generic Class-Based Views
ViewSets and Routers
API Root
Browsable API
Token/JWT Authentication (if configured)
Permissions and Object-Level Permissions
Filtering and Ordering (if configured)
Technologies Used
Python 3.x
Django
Django REST Framework
SQLite
Simple JWT (if enabled)
Project Structure
Django-REST-Framework-Snippets-API/
│
├── snippets/
│   ├── migrations/
│   ├── models.py
│   ├── serializers.py
│   ├── views.py
│   ├── permissions.py
│   ├── urls.py
│   └── tests.py
│
├── tutorial/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── manage.py
├── requirements.txt
└── README.md
Installation
Clone the repository
git clone https://github.com/aartihivare28/Django-REST-Framework-Snippets-API.git
cd Django-REST-Framework-Snippets-API
Create a virtual environment

Windows

python -m venv .venv
.venv\Scripts\activate

Linux/macOS

python3 -m venv .venv
source .venv/bin/activate
Install dependencies
pip install -r requirements.txt
Apply migrations
python manage.py migrate
Create a superuser (optional)
python manage.py createsuperuser
Run the development server
python manage.py runserver

Open:

http://127.0.0.1:8000/
API Endpoints
Method	Endpoint	Description
GET	/snippets/	List all snippets
POST	/snippets/	Create a new snippet
GET	/snippets/<id>/	Retrieve a snippet
PUT	/snippets/<id>/	Update a snippet
PATCH	/snippets/<id>/	Partially update a snippet
DELETE	/snippets/<id>/	Delete a snippet
GET	/users/	List users
GET	/users/<id>/	Retrieve user details
Authentication

This project supports Django REST Framework authentication.

If JWT authentication is configured, obtain an access token using:

POST /api/token/

Refresh the token using:

POST /api/token/refresh/
Permissions
Anonymous users can view snippets.
Authenticated users can create snippets.
Only the owner of a snippet can edit or delete it.
Learning Objectives

This project demonstrates:

Django Models
Serializers
ModelSerializer
HyperlinkedModelSerializer
Function-Based Views
Class-Based Views
Generic Views
Mixins
ViewSets
Routers
Authentication
Permissions
Relationships
Browsable API
Future Improvements
Search and filtering
Pagination
Swagger/OpenAPI documentation
Docker support
PostgreSQL integration
Automated API testing
Deployment

Author
Aarti Hivare

GitHub: https://github.com/aartihivare28

License

This project is created for learning purposes by following the official Django REST Framework tutorial.
