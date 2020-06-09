
## Criar uma instância do EC2

1. Acessar a console do serviço IAM em https://console.aws.amazon.com/iam
2. Criar uma nova política de acesso:
    1. Acessar a opção **Polices** no menu e depois criar no botão **Create policy**
    2. Clicar na aba JSON e colar o seguinte conteúdo:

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
a
    3. Depois, clicar em **Review policy**
    4. Escolher o nome **CodeDeployDemo-EC2-Permissions** e clicar em **Create policy**  

## Referências:

* Create a Service Role for CodeDeploy: https://docs.aws.amazon.com/codedeploy/latest/userguide/getting-started-create-service-role.html
* Create an IAM Instance Profile for Your Amazon EC2 Instances (Console): https://docs.aws.amazon.com/codedeploy/latest/userguide/getting-started-create-iam-instance-profile.html