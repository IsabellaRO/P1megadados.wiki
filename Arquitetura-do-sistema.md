## Arquitetura do sistema
[[https://github.com/IsabellaRO/P1megadados/blob/master/docs/megadadinhos.png|alt=arquitetura]]

A arquitetura do sistema é dada em quatro camadas:

**-Banco de dados:** O banco de dados foi modelado em SQL, mais especificamente utilizando-se o MySQL, mais informações em: [Diagrama Entidade-Relacionamento](https://github.com/IsabellaRO/P1megadados/wiki/Diagrama-Entidade-Relacionamento)

**-Camada de Negócios:** Esta camada é a mais baixa após o banco de dados. Esta camada é quem fará todas as conexões com o banco de dados, todos os requerimentos, sejam eles inserções, remoções, alterações ou busca. Ela que realiza a manipulação de dados quando eles chegam ou precisam ser redirecionados de/para algum formulário HTML.

**-**