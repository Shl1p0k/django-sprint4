# Блогикум

Django-приложение для публикаций с изображениями и комментариями. Читатели просматривают ленту, категории и профили авторов. После регистрации пользователь может публиковать записи, планировать дату выхода и редактировать свои материалы.

## Локальный запуск

Из корня репозитория в Python 3.12:

```bash
python -m venv venv
source venv/bin/activate
python -m pip install -r requirements.txt
python blogicum/manage.py migrate
python blogicum/manage.py loaddata db.json
python blogicum/manage.py runserver
```

В Windows виртуальное окружение активируется командой `venv\Scripts\activate`. Демонстрационные данные из `db.json` можно загрузить в пустую базу или пропустить этот шаг.

Главная страница доступна по адресу http://127.0.0.1:8000/. Для входа в панель администратора по адресу `/admin/` создайте учётную запись командой `python blogicum/manage.py createsuperuser`. Письма сброса пароля сохраняются в `blogicum/sent_emails/`, загруженные изображения — в `blogicum/media/`.

## Проверка

```bash
python -m pytest
python -m flake8 blogicum
```
