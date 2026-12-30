FROM php:8.3-fpm-alpine

RUN docker-php-ext-install -j"$(nproc)" pdo_mysql opcache \
    && mkdir -p /var/lib/php/sessions \
    && chown www-data:www-data /var/lib/php/sessions

RUN mkdir -p /var/www/uploads && chown www-data:www-data /var/www/uploads

COPY php.ini /usr/local/etc/php/conf.d/agenda.ini
COPY pool.conf /usr/local/etc/php-fpm.d/zz-agenda.conf

WORKDIR /var/www
