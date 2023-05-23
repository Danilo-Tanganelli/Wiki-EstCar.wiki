![image](https://github.com/Danilo-Tanganelli/Wiki-EstCar/assets/103859160/c91ea5cf-65ca-402b-97ec-e63e883a6933)

Descrição do diagrama de componentes

SGBD –-> GerenciadorVeiculos: Fornece dados sobre os veículos cadastrados no sistema.

SGBD --> Autenticador: Fornece dados sobre os usuários cadastrados no sistema.

Pagamento --> GerenciadorLocacao: Fornece dados sobre a realização do pagamento.

GerenciadorVeiculos --> GerenciadorLocacao: Fornece dados sobre a disponibilidade dos veículos.

