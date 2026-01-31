# Taskm API with DRF Token Auth

This repository contains a minimal Django project configured with Django REST framework and Token Authentication.

## Setup

1. Create and activate a virtual environment (optional).
2. Install dependencies:

```
pip install -r requirements.txt
```

3. Run initial migrations:

```
python manage.py migrate
```

4. Create a superuser to test token retrieval:

```
python manage.py createsuperuser
```

## Token Authentication

- Obtain a token by POSTing username and password to:

```
POST /api-token-auth/
Content-Type: application/json
{
  "username": "<your-username>",
  "password": "<your-password>"
}
```

- Use the token to call authenticated endpoints by adding the header:

```
Authorization: Token <your-token>
```

## Test Endpoint

Authenticated ping endpoint:

```
GET /api/ping/
Authorization: Token <token>
```

Response:

```
{
  "message": "pong",
  "user": "your-username"
}
```
