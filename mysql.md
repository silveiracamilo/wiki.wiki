# Dump

    mysqldump -u root -peasyqasalite2265 easyqasalite > easyqasalite_dump_20200911.sql

    scp -i easyqasaproducao.pem -f /Users/apple/Documents/camilo/jobs/unius/janpro/assets/ ubuntu@ec2-52-67-231-174.sa-east-1.compute.amazonaws.com/var/www/html/easyqasalite_dump_20200911.sql