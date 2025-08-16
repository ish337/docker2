FROM alpine:3.14

RUN apk add --no-cache apache2

COPY . /var/www/html

COPY . /var/www/localhost/htdocs/

EXPOSE 80

CMD ["httpd", "-D", "FOREGROUND"]
