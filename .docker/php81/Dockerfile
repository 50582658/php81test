FROM php:8.1-fpm-bullseye

# 国内源
# 国内源（适配新版 Debian）
RUN sed -i 's|deb.debian.org|mirrors.aliyun.com|g' /etc/apt/sources.list \
    && sed -i 's|security.debian.org|mirrors.aliyun.com|g' /etc/apt/sources.list

# 安装系统依赖包
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    wget \
    git \
    unzip \
    vim \
    libcurl4-openssl-dev \
    libpng-dev \
    libjpeg62-turbo-dev \
    libfreetype6-dev \
    libmagickwand-dev \
    libxml2-dev \
    libxslt1-dev \
    libzip-dev \
    libbz2-dev \
    libpq-dev \
    libicu-dev \
    libonig-dev \
    libsodium-dev \
    libssl-dev \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# 配置 GD 扩展
RUN docker-php-ext-configure gd \
    --with-freetype \
    --with-jpeg

# 安装 PHP 核心扩展
RUN docker-php-ext-install -j$(nproc) \
    bcmath \
    curl \
    dom \
    exif \
    fileinfo \
    ftp \
    gd \
    intl \
    mbstring \
    mysqli \
    pcntl \
    pdo_mysql \
    pdo_pgsql \
    posix \
    simplexml \
    soap \
    sockets \
    sodium \
    xsl \
    zip \
    bz2

# 安装 PECL 扩展
RUN pecl install redis \
    && pecl install xdebug-3.2.0 \
    && pecl install imagick \
    && docker-php-ext-enable redis xdebug imagick

# 安装 Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# 设置工作目录
WORKDIR /data/www/xndockermgt

# 创建用户
RUN groupadd -g 1000 www-data && useradd -u 1000 -g www-data www-data

# 切换到 www 用户
USER www-data

EXPOSE 9000
CMD ["php-fpm"]