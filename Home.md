# Bem Vindos(as) ao sistema de gerenciamento do TechEdu!

## **Guia de instalação (em Ubuntu)**
### Instalação do Node:

-Seguir os passos em: [https://websiteforstudents.com/install-the-latest-node-js-and-nmp-packages-on-ubuntu-16-04-18-04-lts/](https://websiteforstudents.com/install-the-latest-node-js-and-nmp-packages-on-ubuntu-16-04-18-04-lts/)

### Instalação do MySQL:
-Abrir Prompt de comando e inerir:

`sudo apt-get update`

em seguida: `sudo apt-get install mysql-server`

### Instalação dos pacotes do projeto:
-Abrir o Prompt de comando no diretório do projeto clonado do Git

-Digitar: `npm install` para instalar dependências

### Configurando o database localmente
-Abrir o Prompt de comando na pasta dbtechedu dentro do diretório do projeto e digitar:

`mysql -u root -p` e insira sua senha para acessar o MySQL Server

-Digitar: `source create.sql`, `source alter.sql` e `source inserts.sql`, para criar o banco de dados já com dados inseridos.

## **Executando o projeto**
-Abrir o Prompt de comando no diretório do projeto

-Digitar `node server.js` para iniciar o servidor

-Abra seu browser de preferência e acesse:
[http://localhost:3000/](http://localhost:3000/)