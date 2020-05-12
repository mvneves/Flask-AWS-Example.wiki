
## Introdução

O Docker é uma aplicação que torna simples e fácil executar processos de aplicação em um contêiner, que é como uma máquina virtual, apenas mais portátil, mais amigável, e mais dependente do sistema operacional do host. Para uma introdução detalhada aos diferentes componentes do contêiner Docker, confira [The Docker Ecosystem: An Introduction to Common Components](https://www.digitalocean.com/community/tutorials/the-docker-ecosystem-an-introduction-to-common-components).

Nessa tarefa você fará o passo a passo para começar a utilizar container com Docker.

## Passo 0 - Iniciar uma máquina virtual na AWS

Criar uma máquina virtual na AWS usando uma imagem de Ubuntu server 18.04 LTS. Para mais informações, consulte o passo 1 da página [Criando uma instância de máquina virtual do EC2](https://github.com/mvneves/Flask-AWS-Example/wiki/Criando-uma-inst%C3%A2ncia-de-m%C3%A1quina-virtual-do-EC2#parte-1-criar-uma-nova-inst%C3%A2ncia).

## Passo 1 - Instalar o Docker

Apagando instalações antigas:

<pre>
sudo apt-get remove docker docker-engine docker.io
</pre>

Instalando o Docker:

<pre>
sudo apt-get update
sudo apt-get install docker.io
</pre>

## Passo 2 - Executando o Comando Docker sem Sudo

Por padrão, executar o comando docker requer privilégios de root - isto é, você tem de prefixar o comando com sudo. Se você quiser evitar a necessidade de digitar sudo sempre que você executar o comando docker, adicione o seu usuário ao grupo docker:

<pre>
sudo usermod -aG docker $(whoami)
</pre>

Você precisará deslogar e logar novamente com o mesmo usuário para habilitar essa alteração.

Utilzie o comando `id` para verificar se o procedimento funcionou, por exemplo:
<pre>
$ id
uid=1000(ubuntu) gid=1000(ubuntu) groups=1000(ubuntu),4(adm),20(dialout),24(cdrom),25(floppy),27(sudo),29(audio),30(dip),44(video),46(plugdev),108(lxd),114(netdev),115(docker)
</pre>

Repare o usuário agora faz parte do grupo `115(docker)`. O restante desse roteiro assume que você está executando o comando docker como um usuário do grupo docker. Se você escolher não fazer dessa forma, por favor prefixe os comandos com sudo.
