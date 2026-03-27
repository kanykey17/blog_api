# Blog API (Django DRF)

## Запуск

git clone <repo>
cd blog_api

python -m venv venv
venv\Scripts\activate

pip install -r requirements.txt

python manage.py migrate
python manage.py runserver

## Аутентификация

POST /api/token/

{
  "username": "admin",
  "password": "1234"
}

## Документация

/swagger/