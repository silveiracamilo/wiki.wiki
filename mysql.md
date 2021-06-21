# Dump

    mysqldump -u root -peasyqasalite2265 easyqasalite > easyqasalite_dump_20200911.sql

    scp -i easyqasaproducao.pem ubuntu@ec2-52-67-231-174.sa-east-1.compute.amazonaws.com:/var/www/html/easyqasalite_dump_20200911.sql /Users/apple/Documents/camilo/jobs/unius/janpro/assets/easyqasalite_dump_20200911.sql

# Run SQL File

    mysql -h hostname -u user -peasyqasalite2265 database < path/to/test.sql