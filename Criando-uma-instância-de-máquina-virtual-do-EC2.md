
## Parte 1: Criar uma nova instância

1. Acessar a console do AWS;
2. Escolher a região us-east-1 (N. Virginia);
3. Entrar na opção EC2 na lista de serviços e iniciar o wizard através do botão "Launch Instance";
4. Escolher o sistema operacional Ubuntu Server 16.04 e tipo t2.micro (Free-tier eligible);
5. Baixar chave de acesso (criar uma nova com o seu nome) e conectar via SSH na instância criada;
..1. Volta até a lista de instâncias e localizar a instância recém criada (dica: colocar um nome para instância);
..2. Clicar no botão "Connect" e siga as instruções para conectar-se via SSH;  
6. Instalar um servidor Web:

```
sudo apt-get install apache2
sudo su
echo "Seu nome" > /var/www/html/index.html
```

7. Modificar o Security Groups da instância para permitir acesso via porta 80 (HTTP);
8. Testar o acesso a instância criada através do browser da máquina local

## Parte 2: Iniciar um servidor usando Flask

1. Instalar Virtual Environment:

```
sudo apt-get update
sudo apt-get install virtualenv python2.7 python-pip
````

2. Configurar o locale:
```
sudo locale-gen pt_BR.UTF-8
export LC_ALL="en_US.UTF-8"
export LC_CTYPE="en_US.UTF-8"
sudo dpkg-reconfigure locales
```

3. Criar um novo environment e instalar dependências:
```
mkdir venv
virtualenv venv
source venv/bin/activate
pip install Flask
```

4. Criar um arquivo hello.py com o seguinte conteúdo

```
from flask import Flask
app = Flask(__name__)
 
@app.route('/')
def hello_world():
    return 'Hello, World!'
```

5. Executar o servidor criado:

```
export FLASK_APP=hello.py
flask run --host=0.0.0.0
```

6. Liberar a porta 5000 no Security Group da máquina virtual.

7. Testar o acesso ao serviço via browser do computador local.
