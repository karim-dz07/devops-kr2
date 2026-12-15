# КР №2 · Вариант 1
Номер 9 в списке. Исходный проект [kr2-template](https://gitverse.ru/dgimatdinov/kr2-template), коммит 3ee6c4b. Импорт без .env. Логика приложения и версии зависимостей сохранены.

Доставьте каталог с исключениями .git и .env в ~/kr2 на VM. Выполните в каталоге проекта на Ubuntu с Docker Compose и Nginx.

```bash
(umask 077; test -f .env || echo "REDIS_PASSWORD=$(openssl rand -hex 24)" >.env)
docker compose up -d --build
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/kr2.key -out /etc/ssl/certs/kr2.crt -subj /CN=api.devops.local -addext subjectAltName=DNS:api.devops.local
sudo chmod 600 /etc/ssl/private/kr2.key
sudo install -m644 kr2 /etc/nginx/sites-available/kr2
sudo ln -sfn /etc/nginx/sites-available/kr2 /etc/nginx/sites-enabled/kr2
sudo nginx -t && sudo systemctl reload nginx
```

Сопоставьте api.devops.local с адресом VM, скопируйте только kr2.crt и проверьте `curl --cacert kr2.crt https://api.devops.local/whoami`. Корень увеличивает счётчик, /health работает без Redis. Том redis_data сохраняется после docker compose down.
