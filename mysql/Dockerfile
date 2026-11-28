FROM mysql:8.0
ENV MYSQL_DATABASE=librarydb
COPY my.cnf /etc/mysql/conf.d/library.cnf
COPY init.sql /docker-entrypoint-initdb.d/
EXPOSE 3306
