
## Parte 3: Criar um bucket no serviço S3

1. Entrar na console do AWS;
2. Entrar na opção S3 na lista de serviços;
3. Criar um novo bucket no S3 com o seu nome;
4. Faça o upload de um arquivo nesse backup (sugestão: utilize um arquivo de imagem qualquer);
5. Configure esse arquivo para ser acessível publicamente;
6. Obtenha a URL do arquivo e abra através do browser em uma nova aba.

## Parte 4: Utilizar o serviço S3 via Python

1. Conectar via SSH na instância do EC2 criada anteriormente.
2. Entrar no Virtualenv criado anteriormente
3. Instalar as dependências e executar o serviço:
 
```
source venv/bin/activate
pip install flask_wtf
pip install boto
```

4. Clonar repositório e executar o servidor

```
git clone https://github.com/doobeh/Flask-S3-Uploader.git
cd Flask-S3-Uploader
export FLASK_APP=app.py
flask run --host=0.0.0.0 --port 8080
```

5. Editar os fontes para enviar arquivos para o bucket do S3 criado na parte 1;
Observação: nesse ponto será necessário obter credenciais de acesso para a API do AWS. Para usuário AWS Educate, essas credenciais podem ser obtidas no botão Account Details. 
4. Testar o acesso ao serviço via browser do computador local.

http://ip-publico-vm:8080




