FROM php:8.2-fpm

# Instalar dependências do sistema e extensões PHP
RUN apt-get update && apt-get install -y \
    zip unzip git curl libpng-dev libonig-dev libxml2-dev libzip-dev \
    && docker-php-ext-install pdo_mysql mbstring exif pcntl bcmath gd zip

# Instalar Composer
COPY --from=composer:2.6 /usr/bin/composer /usr/bin/composer

# Definir diretório de trabalho
WORKDIR /var/www

# Copiar código (será substituído pelo volume)
COPY ./src /var/www

# Permissões
RUN chown -R www-data:www-data /var/www

CMD ["php-fpm"]

RUN chown -R www-data:www-data /var/www/storage /var/www/bootstrap/cache
