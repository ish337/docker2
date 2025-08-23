FROM alpine:3.14

RUN apk add --no-cache apache2

COPY 1/ /var/www/html

COPY 1/ /var/www/localhost/htdocs/

EXPOSE 80

CMD ["httpd", "-D", "FOREGROUND"]
