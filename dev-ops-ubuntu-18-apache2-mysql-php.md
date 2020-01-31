https://www.digitalocean.com/community/tutorials/como-instalar-a-pilha-linux-apache-mysql-php-lamp-no-ubuntu-18-04-pt

vi /etc/mysql/mysql.conf.d/mysqld.cnf

comente as seguintes propriedades:
#skip-external-locking
#bind-address

--Adicionando usuário e suas permissões para conectar externamente
entrar em mysql

$ mysql
$ mysql>

CREATE USER 'usersite'@'%' IDENTIFIED BY 'pass123';

GRANT ALL PRIVILEGES ON *.* TO 'usersite'@'%';

FLUSH PRIVILEGES;