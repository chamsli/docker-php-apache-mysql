
FROM php:8.2-apache

# Install PHP extensions for MySQL
RUN docker-php-ext-install pdo_mysql mysqli

# Enable Apache rewrite module
RUN a2enmod rewrite
