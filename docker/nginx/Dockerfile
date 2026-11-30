# Nginx runtime serving static assets and proxying PHP-FPM
FROM nginx:1-alpine

COPY ./docker/nginx/nginx.conf /etc/nginx/conf.d/default.conf
COPY . /app/