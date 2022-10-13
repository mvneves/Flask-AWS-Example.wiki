
## Parte 1: Criar uma nova instância EC2

1. Acessar a [console do AWS](https://console.aws.amazon.com);
2. Escolher a região us-east-1 (N. Virginia);
3. Entrar na opção EC2 na lista de serviços e iniciar o wizard através do botão "Launch Instance";
4. Escolher o sistema operacional Ubuntu Server 22.04 LTS e tipo t2.micro (Free-tier eligible);
5. Habilitar a opção "Auto-assign public IP" na seção de "Network settings";
5. Baixar chave de acesso (criar uma nova com o seu nome) e conectar via SSH na instância criada; Voltar até a lista de instâncias e localizar a instância recém criada (dica: colocar um nome para instância); Clicar no botão "Connect" para ler as instruções para conectar-se via SSH;
8. Testar o acesso a instância criada através via SSH.

## Parte 3: Criar um bucket no serviço S3

1. Entrar na console do AWS;
2. Entrar na opção S3 na lista de serviços;
3. Criar um novo bucket no S3 com o seu nome;
4. Fazer o upload de um arquivo nesse bucket (sugestão: utilize um arquivo de imagem qualquer);
5. Configurar esse arquivo para ser acessível publicamente;
6. Obter a URL do arquivo e abrir através do browser em uma nova aba para validar o acesso publico.

## Parte 4: Utilizar o serviço S3 via Python

1. Conectar via SSH na instância do EC2 criada anteriormente;
2. Entrar no Virtualenv criado anteriormente:
```
source venv/bin/activate
```

3. Clonar repositório e executar o servidor:
```
git clone https://github.com/mvneves/Flask-AWS-Example.git
cd Flask-AWS-Example
pip install -r requirements.txt
export FLASK_APP=app.py
flask run --host=0.0.0.0 --port 8080
```

4. Editar os fontes (ver arquivo config.py) para enviar arquivos para o bucket do S3 criado na etapa anterior (Parte 3); 
    * Observação: nesse ponto será necessário obter credenciais de acesso para a API do AWS. Para usuário AWS Educate, essas credenciais podem ser obtidas no botão Account Details;
5. Testar o acesso ao serviço via browser do computador local:

http://[ip-publico-vm]:8080

Obs: necessário liberar a porta TCP 8080 no Security Group (firewall) da máquina virtual.

6. Adicionar o servidor na inicialização do sistema:
```
sudo cp etc/rc.local /etc/
./run.sh
```

7. Reiniciar a VM e testar novamente para validar que o serviço está subindo automaticamente.