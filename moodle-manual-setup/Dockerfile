# Use PHP 8.2 with Apache
FROM php:8.2-apache

# Install PHP extensions required by Moodle
RUN apt-get update && apt-get install -y \
    libpng-dev libjpeg-dev libfreetype6-dev libxml2-dev libicu-dev libzip-dev \
    git unzip curl libldap2-dev libmagickwand-dev \
    && docker-php-ext-install mysqli intl soap gd zip opcache bcmath \
    && docker-php-ext-enable gd intl soap opcache \
    && rm -rf /var/lib/apt/lists/*

# Enable Apache modules required by Moodle and SSL
RUN a2enmod rewrite headers ssl

# Fix Apache ServerName warning
RUN echo "ServerName localhost" >> /etc/apache2/apache2.conf

# Copy custom PHP configuration
COPY php-moodle.ini /usr/local/etc/php/conf.d/99-moodle.ini

# Set working directory
WORKDIR /var/www/html

# Create moodledata directory
RUN mkdir -p /var/www/moodledata && \
    chown -R www-data:www-data /var/www/moodledata && \
    chmod -R 755 /var/www/moodledata

# Create SSL directory
RUN mkdir -p /etc/apache2/ssl && \
    chown -R www-data:www-data /etc/apache2/ssl && \
    chmod -R 755 /etc/apache2/ssl

# Copy Apache virtual host configurations
COPY apache-ssl-config.conf /etc/apache2/sites-available/000-default.conf
COPY apache-ssl-config.conf /etc/apache2/sites-available/default-ssl.conf

# Enable SSL site
RUN a2ensite default-ssl.conf

# Expose Apache ports (HTTP and HTTPS)
EXPOSE 80 443

# Start Apache in foreground
CMD ["apache2-foreground"]
