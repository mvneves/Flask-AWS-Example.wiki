
## Passo 6:

1. Criar duas instâncias de máquina virtual (uma em cada zona de disponibilidade)
2. Criar "Target Group" (através do menu LOAD BALANCING > Target Groups) e adicionar as duas instâncias criadas;
3. Criar um balanceador de cargas do tipo "Application Load Balancer" e adicionar o target group criado no passo anterior.
4. Adicionar o endereço do balanceador de cargas criado no Route 53
5. Testar acessando o nome via browser da máquina local
