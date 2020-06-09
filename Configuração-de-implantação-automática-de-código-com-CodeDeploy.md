
## Criar uma instância do EC2


### Criar um IAM profile para permitir que a VM possa acessar o S3

1. Acessar a console do serviço IAM em https://console.aws.amazon.com/iam
2. Criar uma ova política de acesso:
3. Acessar a opção **Polices** no menu e depois criar no botão **Create policy**
4. Clicar na aba JSON e colar o seguinte conteúdo:

<pre>
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Action": [
                "s3:Get*",
                "s3:List*"
            ],
            "Effect": "Allow",
            "Resource": "*"
        }
    ]
}
</pre>

5. Depois, clicar em **Review policy**
6. Escolher o nome **CodeDeployDemo-EC2-Permissions** e clicar em **Create policy**  
7. Acessar a opção **Role** no menu lateral e depois criar no botão **Create role**
8. Escolher **AWS service** e, da lista **Choose the service that will use this role** escolher **EC2**
9. Clicar em **Next**
10. Na página **Attached permissions policy**, escolher o nome da política criada anteriormente
11. Clicar em **Next** até a etapa final, escolher o nome do role **CodeDeployDemo-EC2-Instance-Profile** e clicar em **Create role**

## Referências:

* Create a Service Role for CodeDeploy: https://docs.aws.amazon.com/codedeploy/latest/userguide/getting-started-create-service-role.html
* Create an IAM Instance Profile for Your Amazon EC2 Instances (Console): https://docs.aws.amazon.com/codedeploy/latest/userguide/getting-started-create-iam-instance-profile.html