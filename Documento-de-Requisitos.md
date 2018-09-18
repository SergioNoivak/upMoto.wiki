# Resumo

O objetivo desse documento é planejar o desenvolvimento de um aplicativo para dispositivos móveis a fim ajudar no controle financeiro para um motociclista possa se planejar financeiramente para trocar de moto. 

## [RF-Login]
O usuário deverá se logar no sistema com seu email e senha.
### Dependência
nenhuma. 

## [RF-Cadastrar usuário]
O usuário poderá se cadastrar, na primeira etapa, que deve ser obrigatória, com um email e senha. Depois na segunda etapa deve entrar com a sua moto atual e valor em saldo. Na segunda etapa os campos serão opcionais. Caso ocorra a falta de um campo o sistema deverá:
* **na falta de moto** o sistema assumirá que a quantia em caixa para o item moto está zerada.
* **na falta de saldo** o sistema assumirá que a quantia em caixa para o item saldo está zerado, e o sistema deverá recomendar a criação de um saldo.

Se a moto do usuário não constar na base de dados o sistema deve solicitar que o cliente preencha o valor de venda da moto no item saldo, se isso não for feito será assumido valor zero para o caixa de ambos os itens.
Na terceira etapa o usuário deverá preencher as metas que serão descritas no requisito **[RF-Cadastrar Metas]**
### Dependência
Cadastrar Metas,Consultar Tabela de Motos.


## [RF-Produzir Relatório]
O usuário logado poderá produzir relatório várias vezes durante o mês. O relatório irá consistir em um gráfico de pontos e linhas simples com um número de depósitos em um intervalo de tempo escolhido pelo usuário. O cálculo da meta do mês deverá ser   


Caso ocorra a falta do campo o sistema deverá:
* **na falta de moto** o sistema assumirá que a quantia em caixa para o item moto está zerada e pedirá ao usuário preencher o campo saldo com o valor da moto atualizada.


### Dependência
Login,Consultar Tabela de Motos.
 



## [RF-Atualizar saldo ]
O usuário logado poderá atualizar o seu saldo várias vezes durante o mês. O sistema deverá produzir o relatório de situação financeira a cada atualização de saldo. 

### Dependência
Login, Produzir Relatório.


## [RF-Atualizar moto]
O usuário logado poderá atualizar a sua moto várias vezes durante o mês. O sistema deverá produzir o relatório de situação financeira a cada atualização de moto. O sistema deverá recomendar ao usuário a depositar no saldo 10%  em caso de negociação com receita. Caso a negociação for despesa, o sistema deve sugerir que o usuário desconte do saldo o valor de despesa.

Caso ocorra a falta do campo o sistema deverá:
* **na falta de moto** o sistema assumirá que a quantia em caixa para o item moto está zerada e pedirá ao usuário preencher o campo saldo com o valor da moto atualizada.


### Dependência
Login, Produzir Relatório,.
 

## [RF-Cadastrar Meta ]
O usuário não logado deverá cadastrar a sua meta final, que será uma moto. O sistema deverá produzir o relatório de situação financeira a cada atualização de saldo. 

### Dependência
Login, Consultar Tabela de Motos.

## [RF-Atualizar Meta ]
O usuário não logado poderá atualizar a sua meta final, que será uma moto, várias vezes. O sistema deverá produzir o relatório de situação financeira a cada atualização. 

### Dependência
Login, Consultar Tabela de Motos.


## [RF-Atualizar moto]
O usuário logado poderá atualizar a sua moto várias vezes durante o mês. Na falta de moto no banco de dados, o sistema deve prosseguir com **[RF-Atualizar saldo ]**

### Dependência
Login, Produzir Relatório,Atualizar saldo.








