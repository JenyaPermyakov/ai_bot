# AI Bot

Django backend project with a chatbot app, service layer, selectors, API package, bot code, docs, and Docker setup.

## Structure

```text
ai_bot/
├── backend/
│   ├── chatbot/
│   │   ├── migrations/
│   │   ├── services/
│   │   ├── selectors/
│   │   ├── api/
│   │   ├── admin.py
│   │   ├── apps.py
│   │   ├── models.py
│   │   ├── tests.py
│   │   └── views.py
│   ├── config/
│   └── manage.py
├── bot/
├── docs/
├── docker/
├── .env
├── .env.example
├── docker-compose.yml
└── requirements.txt
```

## Local Run

```bash
cd backend
python manage.py runserver
```

## Docker Run

```bash
docker compose up
```
