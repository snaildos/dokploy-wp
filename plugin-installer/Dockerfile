FROM alpine:3.25@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e

# Install required packages
RUN apk upgrade --no-cache && apk add --no-cache bash curl unzip

# Copy the installation script
COPY install-redis-plugin.sh /install-redis-plugin.sh
RUN chmod +x /install-redis-plugin.sh

ENTRYPOINT ["/install-redis-plugin.sh"]
