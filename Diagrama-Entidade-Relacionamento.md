A motivação da utilização deste banco de dados no projeto foi facilitar a organização da empresa TechEdu Academy e também o armazenamento de dados para posterior análise, sobre seus alunos, professores, workshops disponíveis e eventos que vão participar ou participarão. 


![Diagrama-entidade-relacionamento](https://image.ibb.co/cpM4xK/diagramaer.png)

## Tabelas Entidade:
* A tabela Alunos reúne os dados relevantes sobre os alunos que se inscreverão em diversas aulas do TechEdu. Alguns desses dados são nome, data de nascimento, e por meio de qual projeto esse aluno participa do TechEdu.

* A tabela Professores reúne dados relevantes sobre os professores que ministrarão diversas aulas oferecidas pelo TechEdu, como os números da identidade, qual seu curso e semestre na faculdade e etc.

* A tabela eventos reúne as informações importantes sobre todos os eventos que o TechEdu confirmou presença. Alguns desses dados são nome, local, dia e horário do evento e etc.

* A tabela workshops reúne informações importantes para os alunos e ou pessoas que vão contratar o TechEdu entender quais são as opções de Aulas/Dinâmicas/Workshops que o TechEdu oferece atualmente. Exemplos dessas informações são o nome do workshop, seus objetivos de aprendizado e qual a duração esperada de cada aula do workshop.

## Tabelas Relacionamento:
* Cada evento pode ser criado com um, mais de um ou sem a agregação de workshops. Cada workshop pode ser criado com um, mais de um ou sem a agregação à eventos. Quando um workshop é adicionado à um evento, ele passa a ser uma aula, e portanto pertence à tabela de relacionamentos "Aula". Ele intermedia a conexão entre as tabelas "Workshops" e "Eventos".

* Essas aulas podem ser dadas por um ou mais professor e cada professor pode dar uma, mais de uma ou nenhuma aula. Por isso há uma tabela de relacionamento conectando as duas tabelas "Professores" e "Aulas", que é a "AulaProf".

* Cada professor, de acordo com seu conhecimento, pode ministrar determinados workshops ou até mesmo não ministrar nenhum por enquanto, e cada workshop pode ser ministrado por um, alguns ou nenhum professor. A tabela de relacionamento que intermedia as tabelas "Professores" e "Workshops" é a de "Habilidades". 

* Os alunos cadastrados no banco de dados podem participar de uma, nenhuma ou algumas aulas. Uma mesma aula recebe nenhum, um ou alguns alunos, e por isso é necessária a utilização de uma tabela de relacionamento entre as tabelas "Alunos" e "Aulas", e ela chama-se "AulaAluno".