### SERVER ###

mkdir app.git && cd app.git
git init --bare
vi hooks/post-receive

#!/bin/sh
GIT_WORK_TREE=/home/silcamil/public_html git checkout -f

sudo chmod +x hooks/post-receive

### CLIENT ###

vi ~/.ssh/config

Host silveiracamilo
HostName 191.350.204.253
Port 22
User root
IdentityFile /Users/apple/Documents/camilo/jobs/silveiracamilo/
PreferredAuthentications publickey,password


git remote add deploy silveiracamilo:/home/silcamil/public_html/app.git

//se nao tiver chave, for somente senha
git remote add deploy root@191.350.204.253:/home/silcamil/public_html/app.git 


git push deploy master