# PHP-FPM runtime with compiled extensions for GameNest
FROM php:8.3-fpm-alpine

ENV RUN_DEPS \
    zlib \
    libzip \
    libpng \
    libjpeg-turbo \
    postgresql-libs \
    postgresql-client

ENV BUILD_DEPS \
    zlib-dev \
    libzip-dev \
    libpng-dev \
    libjpeg-turbo-dev \
    postgresql-dev

ENV PHP_EXTENSIONS \
    opcache \
    zip \
    gd \
    bcmath \
    pgsql \
    pdo_pgsql

# Compile required PHP extensions and remove build-only dependencies
RUN apk add --no-cache --virtual .build-deps $BUILD_DEPS \
    && docker-php-ext-configure gd --with-jpeg \
    && docker-php-ext-install -j "$(nproc)" $PHP_EXTENSIONS \
    && apk del .build-deps

RUN apk add --no-cache --virtual .run-deps $RUN_DEPS

# PHP runtime and upload limits configuration
RUN echo 'memory_limit = -1' >> /usr/local/etc/php/conf.d/docker-php-memlimit.ini; \
    echo 'upload_max_filesize = 100M' >> /usr/local/etc/php/conf.d/uploads.ini; \
    echo 'post_max_size = 100M' >> /usr/local/etc/php/conf.d/uploads.ini;

COPY . /app
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

WORKDIR /app

# Runtime entrypoint and writable upload directories
COPY docker/php/entrypoint.sh /entrypoint.sh
RUN sed -i 's/\r$//' /entrypoint.sh && chmod +x /entrypoint.sh \
    && mkdir -p /app/public/resources/covers /app/public/resources/downloads \
    && chown -R www-data:www-data /app/public/resources

ENTRYPOINT ["sh", "/entrypoint.sh"]
CMD ["php-fpm"]