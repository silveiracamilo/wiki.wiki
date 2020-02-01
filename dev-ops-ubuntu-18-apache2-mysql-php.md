https://www.digitalocean.com/community/tutorials/como-instalar-a-pilha-linux-apache-mysql-php-lamp-no-ubuntu-18-04-pt

    $:vi /etc/mysql/mysql.conf.d/mysqld.cnf

comente as seguintes propriedades:

    #skip-external-locking
    #bind-address

--Adicionando usuário e suas permissões para conectar externamente
entrar em mysql

    $:mysql
    $:mysql>

    CREATE USER 'usersite'@'%' IDENTIFIED BY 'pass123';

    GRANT ALL PRIVILEGES ON *.* TO 'usersite'@'%';

    FLUSH PRIVILEGES;

----Mod rewrite

    $: a2enmod rewrite

    $: vi /etc/apache2/sites-available/000-default.conf

adicionar em :<VirtualHost *:80>

    <Directory /var/www/html>
        Options Indexes FollowSymLinks MultiViews
        AllowOverride All
        Require all granted
    </Directory>

.htaccess sample wp

    # BEGIN WordPress
    <IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteBase /
    RewriteRule ^index\.php$ - [L]
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteRule . /index.php [L]
    </IfModule>

    # END WordPress