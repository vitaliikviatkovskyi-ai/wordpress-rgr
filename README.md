# РГР з операційних систем

WordPress у Docker Compose на Ubuntu. Nginx приймає HTTPS
і передає PHP-запити до WordPress через FastCGI. MySQL зберігає
дані сайту. WordPress і MySQL мають окремі іменовані томи.

## Відтворення в Ubuntu

1. Скопіюйте .env.example у .env, задайте два різні паролі MySQL
   і обмежте доступ до файла командою chmod 600 .env.
2. Створіть локальні TLS-файли в каталозі certs:

       mkdir -p certs
       openssl req -x509 -nodes -newkey rsa:2048 -days 365 -keyout certs/site.key -out certs/site.crt -subj '/CN=vitalii-kviatkovskyi.local' -addext 'subjectAltName=DNS:vitalii-kviatkovskyi.local'
       chmod 600 certs/site.key

3. Додайте рядок 127.0.0.1 vitalii-kviatkovskyi.local у /etc/hosts.
4. Звільніть порти 80 і 443, виконайте sudo docker compose up -d
   та відкрийте https://vitalii-kviatkovskyi.local/ у браузері Ubuntu.
