## Comandos recorrentes

### Copiando arquivo do servidor para maquina
    scp -i easyqasaproducao.pem ubuntu@ec2-52-67-231-174.sa-east-1.compute.amazonaws.com:/var/www/html/easyqasalite_20200911.zip /Users/apple/Documents/camilo/jobs/unius/janpro/assets/

### Copiando arquivo da maquina para o servidor
    scp -i easyqasaproducao.pem /Users/apple/Documents/camilo/jobs/unius/janpro/assets/easyqasalite_20200911.zip ubuntu@ec2-52-67-231-174.sa-east-1.compute.amazonaws.com:/var/www/html/

### Verificar o espaço livre em disco no Linux
    df -h

### Verificar memoria
    top

### Compactar arquivo
    zip -r easyqasalite_20200911.zip easyqasalite

### DesCompactar arquivo
    unzip easyqasalite_20200911_clearcache.zip

### ver lista de crons configurados no server
    crontab -l

### adicionando crons
    crontab -e

### Lets encrypt gerando ssl
    sudo certbot --apache -d your_domain -d www.your_domain