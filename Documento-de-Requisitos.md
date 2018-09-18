# Resumo

O objetivo desse documento é planejar o desenvolvimento de um aplicativo para dispositivos móveis a fim ajudar no controle financeiro para um motociclista possa se planejar financeiramente para trocar de moto. 

## [RF-Login]
O usuário deverá se logar no sistema com seu email e senha.
### Dependência
nenhuma. 

## [RF-Cadastrar usuário]
O usuário poderá se cadastrar, na primeira etapa, que deve ser obrigatória, com um email e senha. Depois na segunda etapa deve entrar com a sua moto atual e valor em poupança. Na segunda etapa os campos serão opcionais. Caso ocorra a falta de um campo o sistema deverá:
* **na falta de moto** o sistema assumirá que a quantia em caixa para o item moto está zerada.
* **na falta de poupança** o sistema assumirá que a quantia em caixa para o item poupança está zerada, e o sistema deverá recomendar a criação de uma poupança.

Se a moto do usuário não constar na base de dados o sistema deve solicitar que o cliente preencha o valor de venda da moto no item poupança, se isso não for feito será assumido valor zero para o caixa de ambos os itens.

### Dependência
nenhuma. 

## [RF-Atualizar saldo de poupança]
O usuário logado poderá atualizar o seu saldo em poupança várias vezes durante o mês. O sistema deverá produzir o relatório de situação financeira a cada atualização de saldo. 

### Dependência
Login. 




