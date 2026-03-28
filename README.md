# Минимальный веб-корень

Файлы:

- `index.php` — заглушка
- `bitrix_server_test.php` — тест сервера для 1С-Битрикс

## Apache

```bash
sudo apt install apache2 libapache2-mod-php8.3
sudo mkdir -p /var/www/php-site
sudo cp -a /path/to/php-site/. /var/www/php-site/
sudo chown -R www-data:www-data /var/www/php-site
sudo cp apache-site.conf.example /etc/apache2/sites-available/php-site.conf
sudo a2dissite 000-default
sudo a2ensite php-site
sudo systemctl reload apache2
```

Сайт должен лежать вне `/root` (например `/var/www/php-site`), иначе `www-data` не прочитает файлы.

## Встроенный PHP (проверка)

```bash
cd /path/to/php-site && php -S 0.0.0.0:8080
```
# task_1
# task_1
# task_1
# task_1
# task_1
# task_1
# task_1
