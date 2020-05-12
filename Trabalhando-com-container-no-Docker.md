
## Introdução

O Docker é uma aplicação que torna simples e fácil executar processos de aplicação em um contêiner, que é como uma máquina virtual, apenas mais portátil, mais amigável, e mais dependente do sistema operacional do host. Para uma introdução detalhada aos diferentes componentes do contêiner Docker, confira [The Docker Ecosystem: An Introduction to Common Components](https://www.digitalocean.com/community/tutorials/the-docker-ecosystem-an-introduction-to-common-components).

Nessa tarefa você fará o passo a passo para começar a utilizar container com Docker.

## Passo 0 - Iniciar uma máquina virtual na AWS

Criar uma máquina virtual na AWS usando uma imagem de Ubuntu server 18.04 LTS. Para mais informações, consulte a pagina [Criando uma instância de máquina virtual do EC2](https://github.com/mvneves/Flask-AWS-Example/wiki/Criando-uma-inst%C3%A2ncia-de-m%C3%A1quina-virtual-do-EC2).

## Passo 1 - Instalando o Docker

Apagando instalações antigas:

`sudo apt-get remove docker docker-engine docker.io`

Instalando o Docker:

`sudo apt-get update`
`sudo apt-get install docker.io`

## Passo 2 - Executando o Comando Docker sem Sudo

Por padrão, executar o comando docker requer privilégios de root - isto é, você tem de prefixar o comando com sudo. Ele também pode ser executado por um usuário no grupo docker, que é automaticamente criado durante a instalação do Docker. Se você tentar executar o comando docker sem prefixá-lo com sudo ou sem ser do grupo docker, você obterá uma saída semelhante a essa:

Output
docker: Cannot connect to the Docker daemon. Is the docker daemon running on this host?.
See 'docker run --help'.

Se você quiser evitar digitar sudo sempre que você executar o comando docker, adicione o seu usuário ao grupo docker:

`sudo usermod -aG docker $(whoami)`

Você precisará deslogar e logar novamente com o mesmo usuário para habilitar essa alteração.

Se você precisar adicionar um usuário com o qual você não está logado ao grupo docker, declare aquele usuário explicitamente usando:

`sudo usermod -aG docker username`

O restante desse artigo assume que você está executando o comando docker como um usuário do grupo docker. Se você escolher não fazer dessa forma, por favor prefixe os comandos com sudo.

