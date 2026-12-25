# ==============================================================================
# Все образы проекта: FrankenPHP, PHP 8.5
# ==============================================================================
# Context: корень проекта (.)
# Stages:
#   php-base         — общая база: PHP, расширения, Composer
#   development      — dev-среда: Xdebug, код монтируется с хоста
#   node             — PHP и Node.js: Vite в разработке и сборка фронтенда
#   vendor           — рабочие пакеты Composer
#   frontend-build   — собранные CSS и JS
#   production       — prod-образ: код, пакеты и CSS с JS внутри
#   ssr              — сервер SSR для Inertia (по желанию)
# ==============================================================================

FROM dunglas/frankenphp:1.14.3-php8.5.14-trixie AS php-base

# Расширения PHP: install-php-extensions уже есть в образе FrankenPHP
RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends curl git unzip; \
    rm -rf /var/lib/apt/lists/*; \
    install-php-extensions pdo_pgsql pgsql gd bcmath zip intl sockets pcntl redis

COPY --from=composer:2.11.4 /usr/bin/composer /usr/bin/composer

# Рабочие папки FrankenPHP: процесс работает не от root
RUN chown -R www-data:www-data /config /data

# Проверка из образа годится только для сервера, а здесь работают и очередь,
# и планировщик. Своя проверка сервера — в compose-файлах
HEALTHCHECK NONE

WORKDIR /var/www/laravel
RUN chown www-data:www-data /var/www/laravel

STOPSIGNAL SIGTERM
EXPOSE 8000

# ==============================================================================
# Development образ: код и vendor приходят с хоста
# ==============================================================================
FROM php-base AS development

# Xdebug включается через XDEBUG_MODE в .env
RUN install-php-extensions xdebug

COPY docker/php/php.ini /usr/local/etc/php/conf.d/local.ini

USER www-data

CMD ["php", "artisan", "octane:start", "--server=frankenphp", "--host=0.0.0.0", "--port=8000"]

# ==============================================================================
# Node.js вместе с PHP: некоторые плагины Vite вызывают php artisan
# ==============================================================================
FROM node:24.24.0-trixie-slim AS node-image

FROM php-base AS node

RUN apt-get update && apt-get install -y --no-install-recommends libstdc++6 libatomic1 && rm -rf /var/lib/apt/lists/*
COPY --from=node-image /usr/local/bin/node /usr/local/bin/node
COPY --from=node-image /usr/local/lib/node_modules /usr/local/lib/node_modules
RUN ln -s ../lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm; \
    ln -s ../lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx; \
    mkdir node_modules; \
    chown www-data:www-data node_modules

# Кеш npm: домашняя папка www-data доступна не во всех образах
ENV HOME=/tmp

USER www-data

CMD ["npm", "run", "dev"]

# ==============================================================================
# Зависимости отдельным слоем: он не пересобирается при правках кода
# ==============================================================================
FROM php-base AS vendor

COPY composer.json composer.lock ./
RUN composer install --no-dev --no-interaction --no-scripts --no-autoloader --no-progress

# ==============================================================================
# Сборка фронтенда. vendor нужен стилям Flux (Livewire) и пагинации,
# PHP — плагину Wayfinder (Inertia)
# ==============================================================================
FROM node AS frontend-build

USER root

COPY package.json package-lock.json* .npmrc* ./
RUN if [ -f package-lock.json ]; then npm ci; else npm install; fi

COPY --from=vendor /var/www/laravel/vendor ./vendor
COPY . ./

ARG VITE_APP_NAME=Laravel

# build:ssr есть в наборе Inertia: собирает и обычные файлы, и версию для сервера SSR
RUN set -eux; \
    mkdir -p bootstrap/cache storage/framework/cache/data storage/framework/sessions storage/framework/views storage/logs; \
    composer dump-autoload --no-dev --no-scripts; \
    if grep -q '"build:ssr"' package.json; then npm run build:ssr; else npm run build; fi

# ==============================================================================
# Production образ: код, пакеты и собранный фронтенд внутри
# ==============================================================================
FROM php-base AS production

COPY docker/php/php.prod.ini /usr/local/etc/php/conf.d/local.ini

COPY --from=vendor /var/www/laravel/vendor ./vendor
COPY . ./
COPY --from=frontend-build /var/www/laravel/public/build ./public/build

# Код принадлежит root, писать приложение может только в storage и bootstrap/cache
RUN set -eux; \
    mkdir -p \
      bootstrap/cache \
      storage/app/private storage/app/public storage/logs \
      storage/framework/cache/data storage/framework/sessions storage/framework/views; \
    composer dump-autoload --no-dev --classmap-authoritative --no-scripts; \
    php artisan package:discover --ansi; \
    ln -s /var/www/laravel/storage/app/public public/storage; \
    chown -R www-data:www-data storage bootstrap/cache

USER www-data

CMD ["php", "artisan", "octane:start", "--server=frankenphp", "--host=0.0.0.0", "--port=8000"]

# ==============================================================================
# SSR для Inertia: собирается, только если включён (COMPOSE_PROFILES=ssr)
# ==============================================================================
FROM frontend-build AS ssr-files

RUN npm prune --omit=dev

FROM node-image AS ssr

ENV NODE_ENV=production
WORKDIR /app

COPY --from=ssr-files /var/www/laravel/package.json ./
COPY --from=ssr-files /var/www/laravel/node_modules ./node_modules
COPY --from=ssr-files /var/www/laravel/bootstrap/ssr ./bootstrap/ssr

USER node

EXPOSE 13714

# Имя файла зависит от проекта: app.js или ssr.js
CMD ["sh", "-c", "for f in ssr.js app.js ssr.mjs app.mjs; do [ -f bootstrap/ssr/$f ] && exec node bootstrap/ssr/$f; done; echo 'Нет сборки SSR в bootstrap/ssr'; exit 1"]
