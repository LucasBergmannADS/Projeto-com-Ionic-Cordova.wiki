# Framework
-Ionic é um framework criado no final de 2013 que visa a criação de aplicações híbridas para dispositivos móveis.

-Cordova é responsável por fazer seu código Javascript acessar recursos nativos do dispositivo, como câmera, GPS, acelerômetro, dentre outros. 

## Pré-requisitos
Para utilizar o Ionic e desenvolvedor aplicações móveis com o Cordova é necessário ter instalado as seguintes dependências:

- ATENÇÃO: É IMPORTANTE ESTAR NA ULTIMA VERSÃO DO NodeJS E SUAS DEPENDÊNCIAS ATUALIZADAS.

- NodeJS
- NPM
- Para a realização do CRUD usei o FireBase para o banco, isto fica a critério do desenvolvedor decidir qual base de dados usar, vou deixar um tutorial a parte para interessados.
## Como começar
Uma vez com NodeJS e o NPM instalados, é necessário instalar 2 módulos globais.

- Execute no console:    npm install -g ionic cordova
---------------------------------------------------------
- Uma vez com esses dois módulos instalados, usaremos o gerador do Ionic CLI para criar um novo projeto.

- Execute no console: ionic start nomedoprojeto tabs
-------------------------------------------------------
- A sintaxe para a criação de uma nova aplicação é ionic start NOME_DO_APP TIPO_DO_GENERATOR. Existem hoje 3 tipos de projeto base que são tabs, blank e sidemenu.

### Uma vez com o projeto criado, podemos roda-lo com o comando: ionic serve

-------------------------------

## Mercado

- Abaixo Informações de 2016
---------------------------
![Popularidade](https://uploaddeimagens.com.br/images/001/483/856/original/pop.png?1530077435)

- Abaixo Informações de 2017
-----------------------------
![2017](https://uploaddeimagens.com.br/images/001/483/860/original/pop2.png?1530077858)
- Abaixo Apps realizados por Ionic
------------------------------------------
![apps](https://uploaddeimagens.com.br/images/001/483/867/original/pop3.png?1530078127)
-----------------------------
# [Clique aqui para a Consulta de Apps realizados](https://showcase.ionicframework.com/apps/archive)

-----------------------------------------------

## Vantagens
A grande vantagem do Ionic é que seu desenvolvimento foi pensado em utilizar os recursos mais novos do CSS, HTML e JavaScript com o objetivo de prover para o desenvolvedor uma gama de componentes pré-prontos de alta qualidade e desempenho;

A equipe por trás da ferramenta está trabalhando a todo vapor lançando correções e melhorias continuamente e ouvindo bastante os desenvolvedor que a estão utilizando;

É também um ótimo projeto para contribuir pois o desenvolvimento é bastante simples e a comunidade é bastante receptiva.

-----------------------
## Desvantagens
Pode haver problemas de desempenho se você precisar usar muitos retornos de chamada para o código nativo;

Se seus usuários preferirem a aparência da interface do usuário nativa, a mesma aparência da interface do usuário em todos os dispositivos pode desativá-los;

O desenvolvimento de gráficos avançados ou transições interativas será difícil.

-----------------------

## Objetivo do projeto
Trazer um pouco deste Framework que pode ser utilizado em muitas aplicações, o CRUD que foi realizado é uma agenda que armazena nome e numero do contato, alem de excluir e alterar, uma pequena demonstração do que se pode realizar com o Framework.
