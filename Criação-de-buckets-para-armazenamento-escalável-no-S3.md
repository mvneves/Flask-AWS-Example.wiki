
## Parte 1: Criar um bucket no serviço S3

Seguir os passos do seguinte tutorial [[[1]| https://aws.amazon.com/getting-started/tutorials/backup-files-to-amazon-s3]].


## Parte 2: Utilizar o serviço S3 via Python

```
pip install flask_wtf
pip install boto
git clone https://github.com/doobeh/Flask-S3-Uploader.git
cd Flask-S3-Uploader
export FLASK_APP=app.py
flask run --host=0.0.0.0
```

Editar os fontes para enviar arquivos para o bucket do S3 criado na parte 1.

Referências:

[1]. https://aws.amazon.com/getting-started/tutorials/backup-files-to-amazon-s3
