![image](https://github.com/Danilo-Tanganelli/Wiki-EstCar/assets/103859160/38a44204-74e8-4c21-89ec-297916df1432)

Descrição do diagrama de componentes

SGBD –-> GerenciadorVeiculos: Fornece dados sobre os veículos cadastrados no sistema.

SGBD --> Autenticador: Fornece dados sobre os usuários cadastrados no sistema.

Pagamento --> GerenciadorLocacao: Fornece dados sobre a realização do pagamento.

GerenciadorVeiculos --> GerenciadorLocacao: Fornece dados sobre a disponibilidade dos veículos.

