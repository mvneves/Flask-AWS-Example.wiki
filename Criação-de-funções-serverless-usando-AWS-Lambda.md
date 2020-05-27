
## Parte 5: Criar uma função Lambda

1. Criar dois buckets no S3: um com um nome qualquer e o segundo o o mesmo nome, mas com um sufixo com resized (ex: neves e nevesresized)
2. Entrar no serviço Lambda pela console AWS
3. Criar uma função lambda usando a opção "Author from scratch"
4. Definir um nome para função
5. Escolher o "role" existente chamado robomaker_students
6. Usar as seguintes opções:

   - Code entry type: upload .zip file
   - Runtime: Python 3.6
   - Handler: CreateThumbnail.handler

7. Fazer upload do arquivo [CreateThumbnail.zip](https://drive.google.com/uc?id=1Gtzzy55ass4NXQq1E7Ezjwvi6kDIjLHA&export=download)

8. Ir na aba trigger em configurar o lançamento da função a cada evento de criação de objeto no S3 (Object Created) no bucket criado no passo 1

9. Testar: fazer upload de uma imagem para o primeiro bucket, logo após verificar o conteúdo do bucket com sufixo resized. Você também pode realizar este teste usando o servidor de upload executado nos passos anteriores.

Obs: o arquivo CreateThumbnail.zip foi criado seguindo o [tutorial](https://docs.aws.amazon.com/lambda/latest/dg/with-s3-example-deployment-pkg.html#with-s3-example-deployment-pkg-python) da Amazon na seção Python. Se alguém se interessar em reproduzir, basta seguir os passos da secão Python.
