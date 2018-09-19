## Arquitetura do sistema
[[https://github.com/IsabellaRO/P1megadados/blob/master/docs/megadadinhos.png|alt=arquitetura]]

A arquitetura do sistema é dada em quatro camadas:

**-Banco de dados:** O banco de dados foi modelado em SQL, mais especificamente utilizando-se o MySQL, mais informações em: [Diagrama Entidade-Relacionamento](https://github.com/IsabellaRO/P1megadados/wiki/Diagrama-Entidade-Relacionamento)

**-Camada de Negócios:** Esta camada é a mais baixa após o banco de dados. Esta camada é quem fará todas as conexões com o banco de dados, todos os requerimentos, sejam eles inserções, remoções, alterações ou busca. Ela que realiza a manipulação de dados quando eles chegam ou precisam ser redirecionados de/para algum formulário HTML.

**-Camada de Aplicação:** Esta camada já se relaciona diretamente com o usuário, sendo ela quem fornece os _endpoints_ que o usuário usará em seu browser. Estes endpoint são redirecionados em forma de _requests_ para o servidor (Camada de Negócios) que gerará as _views_ para o usuário.

**-Interface do Usuário:** Em nosso caso, bastante autoexplicativa, é uma camada apenas de pequenos tratamentos de dados, apenas em casos onde é necessário o envio destes para a Camada de Aplicação. Majoritariamente é uma camada apenas de interface, mostrando os dados retirados do banco de dados.