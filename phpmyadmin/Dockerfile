FROM phpmyadmin:latest@sha256:71ef851deb993e6afa458affe78990e7326cd5fdd5fae2d283121a0d5d26fc65

RUN apt-get update && apt-get upgrade -y && rm -rf /var/lib/apt/lists/*

COPY php-security/ensure-patched-php.sh /usr/local/bin/ensure-patched-php
RUN chmod +x /usr/local/bin/ensure-patched-php \
    && ensure-patched-php \
    && apache2ctl -t
