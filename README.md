1. Створив yml файл, з сервісами 
metabase_zero для metabase
postgres_zero для postgress
2. Ств. .env файл з змінними для шифрування
3. Ств. файлу з паролем для автентифіувції:
    sudo apt install apache2-utils
    щоб работало ств пароля
    htpasswd -c .htpasswd admin
    ств юзера
    потім пароль ввожу
4. Volume (3 неоголошені волюми):
    - ./pg_data_zero:/var/lib/postgresql/data
    для звязку бд локально

    - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
    підключаю свій файл конфігурації
    (для reverse proxy та autentification)

    - ./htpasswd/.htpasswd:/etc/nginx/.htpasswd:ro
    файл з паролем копіюю в контейнер з nginx

5. Всі сервіси в одній мережі

6. Спочатку запускається контейнер з бд, слідом за ним контейнер з metabase, і вже тоді nginx

7. Конфіг та yml файли описані коментарями