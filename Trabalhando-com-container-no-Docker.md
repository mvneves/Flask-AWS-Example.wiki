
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

## Passo 3 - Utilizando o comando docker

Com o docker instalado e funcionando, agora é hora de começar a familiarizar-se com o utilitário de linha de comando. Utilizar o docker consiste em passar a ele uma cadeia de opções seguida de argumentos. Para ver todos os subcomandos disponíveis, digite:

<pre>
docker
</pre>

A partir do Docker 1.11.1, a lista completa de subcomandos disponíveis inclui:

<pre>
Usage:	docker [OPTIONS] COMMAND

A self-sufficient runtime for containers

...

Commands:
  attach      Attach local standard input, output, and error streams to a running container
  build       Build an image from a Dockerfile
  commit      Create a new image from a container's changes
  cp          Copy files/folders between a container and the local filesystem
  create      Create a new container
  diff        Inspect changes to files or directories on a container's filesystem
  events      Get real time events from the server
  exec        Run a command in a running container
  export      Export a container's filesystem as a tar archive
  history     Show the history of an image
  images      List images
  import      Import the contents from a tarball to create a filesystem image
  info        Display system-wide information
  inspect     Return low-level information on Docker objects
  kill        Kill one or more running containers
  load        Load an image from a tar archive or STDIN
  login       Log in to a Docker registry
  logout      Log out from a Docker registry
  logs        Fetch the logs of a container
  pause       Pause all processes within one or more containers
  port        List port mappings or a specific mapping for the container
  ps          List containers
  pull        Pull an image or a repository from a registry
  push        Push an image or a repository to a registry
  rename      Rename a container
  restart     Restart one or more containers
  rm          Remove one or more containers
  rmi         Remove one or more images
  run         Run a command in a new container
  save        Save one or more images to a tar archive (streamed to STDOUT by default)
  search      Search the Docker Hub for images
  start       Start one or more stopped containers
  stats       Display a live stream of container(s) resource usage statistics
  stop        Stop one or more running containers
  tag         Create a tag TARGET_IMAGE that refers to SOURCE_IMAGE
  top         Display the running processes of a container
  unpause     Unpause all processes within one or more containers
  update      Update configuration of one or more containers
  version     Show the Docker version information
  wait        Block until one or more containers stop, then print their exit codes

Run 'docker COMMAND --help' for more information on a command.
</pre>



    attach    Attach to a running container
    build     Build an image from a Dockerfile
    commit    Create a new image from a container's changes
    cp        Copy files/folders between a container and the local filesystem
    create    Create a new container
    diff      Inspect changes on a container's filesystem
    events    Get real time events from the server
    exec      Run a command in a running container
    export    Export a container's filesystem as a tar archive
    history   Show the history of an image
    images    List images
    import    Import the contents from a tarball to create a filesystem image
    info      Display system-wide information
    inspect   Return low-level information on a container or image
    kill      Kill a running container
    load      Load an image from a tar archive or STDIN
    login     Log in to a Docker registry
    logout    Log out from a Docker registry
    logs      Fetch the logs of a container
    network   Manage Docker networks
    pause     Pause all processes within a container
    port      List port mappings or a specific mapping for the CONTAINER
    ps        List containers
    pull      Pull an image or a repository from a registry
    push      Push an image or a repository to a registry
    rename    Rename a container
    restart   Restart a container
    rm        Remove one or more containers
    rmi       Remove one or more images
    run       Run a command in a new container
    save      Save one or more images to a tar archive
    search    Search the Docker Hub for images
    start     Start one or more stopped containers
    stats     Display a live stream of container(s) resource usage statistics
    stop      Stop a running container
    tag       Tag an image into a repository
    top       Display the running processes of a container
    unpause   Unpause all processes within a container
    update    Update configuration of one or more containers
    version   Show the Docker version information
    volume    Manage Docker volumes
    wait      Block until a container stops, then print its exit code
Para ver as chaves disponíveis para um comando específico, digite:

docker subcomando-docker --help
Para ver informações globais de sistema sobre o Docker, utilize:

docker info
