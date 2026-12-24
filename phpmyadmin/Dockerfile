FROM phpmyadmin:latest@sha256:f56eda31dc741a8e2e785ca74afc825e368f1f6dc4ee2f85e70e69c47de5f0c1

RUN apt-get update && apt-get upgrade -y && rm -rf /var/lib/apt/lists/*

COPY php-security/ensure-patched-php.sh /usr/local/bin/ensure-patched-php
RUN chmod +x /usr/local/bin/ensure-patched-php \
    && ensure-patched-php \
    && apache2ctl -t
