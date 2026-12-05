FROM php:8.2-apache

# PHP database driver and Apache URL rewriting (needed by .htaccess)
RUN docker-php-ext-install pdo pdo_mysql \
    && a2enmod rewrite

# The app is served at /tasty_trails because the router and .htaccess expect that base path
RUN printf '<Directory /var/www/html/tasty_trails>\n    AllowOverride All\n    Require all granted\n</Directory>\n' > /etc/apache2/conf-available/tasty-trails.conf \
    && a2enconf tasty-trails \
    && printf '<?php header("Location: /tasty_trails/"); exit;' > /var/www/html/index.php

COPY . /var/www/html/tasty_trails
RUN mkdir -p /var/www/html/tasty_trails/uploads/menu /var/www/html/tasty_trails/uploads/profiles \
    && chown -R www-data:www-data /var/www/html/tasty_trails/uploads

EXPOSE 80
