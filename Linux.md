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

### Compactar tar gzip
    tar -czf projetos.tar.gz Projetos/

### DesCompactar tar gzip
    tar -xzf projetos.tar.gz

### ver lista de crons configurados no server
    crontab -l

### adicionando crons
    crontab -e

<pre>
O crontab respeita esta sintaxe.
- - - - -
| | | | |
| | | | +-----   dia da semana (0 - 6) (domingo=0)
| | | +-------   mês (1 - 12)
| | +---------  dia do mês (1 - 31)
| +-----------  hora (0 - 23)
+------------- minuto (0 - 59)  
</pre>

de 10 em 10 min<br>
*/10 * * * *
<br><br>
todo dia as 18h30<br>
30 18 * * *
<br><br>
todo dia 1 as 18h30<br>
30 18 1 * *

### Lets encrypt gerando ssl
    sudo certbot --apache -d your_domain -d www.your_domain


### Copiando chave publica
<pre>pbcopy < ~/.ssh/id_rsa.pub</pre>

### Verificando espaço em disco consumido por pastas
<pre>du -hsx * | sort -rh | head -20</pre>