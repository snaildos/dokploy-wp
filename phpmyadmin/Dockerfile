FROM phpmyadmin:latest@sha256:fdc649bd0f1aeef696807e6fe26fb727ccb82aea8505cf2740719b0132ab4fcd

RUN apt-get update && apt-get upgrade -y && rm -rf /var/lib/apt/lists/*

COPY php-security/ensure-patched-php.sh /usr/local/bin/ensure-patched-php
RUN chmod +x /usr/local/bin/ensure-patched-php \
    && ensure-patched-php \
    && apache2ctl -t
