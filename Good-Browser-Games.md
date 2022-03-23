---

**Índice**

- [1. Introdução](#1-introdução)
- [2. Informações sobre o projeto](#2-informações-sobre-a-empresa)
- [3. Escopo do projeto](#3-escopo-do-projeto)
- [4. Interessados](#4-interessados)
- [5. Objetivos funcionais](#5-objetivos-funcionais)
- [6. Objetivos não-funcionais](#6-objetivos-não-funcionais)
- [7. COTS (Commercial Off-The-Shelf)](#7-cots-commercial-off-the-shelf)
- [8. Casos de uso](#8-casos-de-uso)
  - [8.1. Acessar funções restritas](#81-acessar-funções-restritas)
  - [8.2. Efetuar registro](#82-efetuar-registro)
  - [8.3. Efetuar seu próprio pedido](#83-efetuar-seu-próprio-pedido)
  - [8.4. Efetuar pedido para o cliente](#84-efetuar-pedido-para-o-cliente)
- [9. Wireframes](#9-wireframes)
- [10. Diagrama de classes de domínio](#10-diagrama-de-classes-de-domínio)

---
# 1. Introdução

Este é um documento de especificação de requisitos para um novo aplicativo web de avaliação de jogos. 

O sistema deverá permitir que usuários e administradores naveguem pelo catálogo de jogos cadastrados, em que usuários poderão realizar avaliações de jogos, visualizar outras avaliações e classificá-las como úteis ou não. O administrador poderá cadastrar, criar categorias de jogos e alterar seus nomes, se necessário.

Este documento descreve os requisitos não-funcionais, modela os requisitos funcionais com casos de uso e modela os conceitos do domínio do problema.


# 2. Informações sobre o projeto

O Projeto Good Browser Games foi proposto como tema de desenvolvimento para a aula de Pratica Profissional em Analise e Desenvolvimento de Sistemas, o foco principal do projeto é a criação de um Web App de avaliações de jogos de navegador que funcionára como uma comunidade, onde o usuário pode consultar avaliações feitas por outros e determinar se as mesmas foram úteis ou não, dessa forma as avaliações terão mais integridade, além disso, o membro poderá criar suas próprias avaliações sobre jogos, podendo avaliar de 1 a 5 estrelas e deixar seu feedback. A plataforma contará com um sistema de recomendação por algoritmo, que, com base em suas avaliações e buscas recentes, he trará sugestões de jogos similares ou que encaixem com seu perfil.


# 3. Escopo do projeto

O escopo deste projeto é um sistema web que permite que seus usuários naveguem pelo catálogo de jogos cadastrados e os avaliem.

A engine de pesquisa web será adquirida como um componente pronto para o novo sistema. Os detalhes internos desta engine não fazem parte deste projeto. Questões de segurança do site, além da proteção por senha no próprio site, também não são parte do projeto.

> Observação do professor: neste exemplo, deixei como parte do projeto somente a proteção por senha, assumindo que as demais questões de segurança serão tratadas pela equipe de operações. No caso do projeto do seu grupo, será necessário tratar destes outros aspectos de segurança.


# 4. Interessados

Aqueles que irão se beneficiar diretamente e aqueles que serão afetados pelo novo sistema:

* Usuários: Conseguirão navegar pelo site para buscar e avaliar jogos. Poderão visualizar avaliações de outros usuários e classificá-las como úteis ou não.

* Administradores: Conseguirão navegar pelo site e cadastrar jogos e categorias, além de alterar o nome e gerar relatórios sobre os jogos.


# 5. Objetivos funcionais

1. O sistema deverá permitir que usuários busquem e avaliem jogos.  
   
   Para os usuários, isso será útil para observar jogos que são realmente engajados e interessantes.

   Isto poderá facilitar a elaboração de relatórios de jogos para o administrador, visto que ele terá dados de satisfação ou não do público.

2. O sistema deverá permitir que os administradores cadastrem e criem catálogos de jogos.  
   
   Isto resultará em um sistema mais organizado, tornando a navegação mais fácil e rápida.

3. O sistema deverá permitir que os usuários visualizem outras avaliações e as classifiquem como úteis ou não.

   Isto reduzirá o tempo para um usuário de buscar jogos mais interessantes, visto que isso será filtrado de acordo com o nível de satisfação.

4. O sistema deverá permitir que sejam realizadas pesquisas em todo o texto das páginas web a que o usuário tem acesso. O sistema deverá permitir as seguintes pesquisas:
   * pesquisar todas as palavras
   * pesquisar qualquer uma das palavras
   * pesquisar a frase exata

5. O sistema deverá permitir que os *whitepapers* sejam acessados nas páginas dos próprios produtos.

   Isto permitirá que os usuários encontrem sozinhos as informações, reduzindo o custo de suporte ao cliente.

6.  O sistema deverá permitir que o status do usuário seja armazenado para a próxima vez que ele retornar à aplicação web.
    
    Isto reduzirá o tempo de visita do usuário, pois ele não precisará fornecer novamente dados que ele já entrou em uma visita anterior.

7. O sistema deverá fornecer ao administrador as informações de navegação do usuário.

   Esta informação permitirá que o administrador determine qual informação disparou a busca do jogo e ajudará a abordar usuários em potencial de forma mais efetiva, através de recomendações.



# 6. Objetivos não-funcionais

a. O sistema deverá estar completamente operacional pelo menos 99.99% do tempo.

b. O tempo fora do ar após uma falha não deverá exceder 0.5 hora.

c. O administrador deverá ser capaz de utilizar o sistema em seu trabalho após um treinamento de 2 dias.

d. Um usuário que já sabe qual jogo lhe interessa deve ser capaz de localizar e ver a página do jogo em 20 segundos.

e. O número de páginas web pelas quais o usuário precisa navegar para acessar a informação do produto a partir da página principal não deve ser maior do que 2.

f. O sistema deverá ser capaz de suportar 1000 usuários simultâneos.

g. O tempo médio para visualizar uma página web em uma conexão de 1Mbps não deverá exceder 5 segundos.

h. O tempo médio para baixar e visualizar um *whitepaper* em uma conexão de 1Mbps não deverá exceder 10 segundos.

i. O sistema deverá oferecer acesso protegido por senha para páginas web que são acessadas somente por administradores.

j. Os dados de transação devem ser transmitidos de forma criptografada.

k. O sistema deverá ser capaz de acomodar novos produtos e novas linhas de produto sem necessidade de alterações na sua implementação.

l. O site web do sistema deverá ser visível nos navegadores Mozilla Firefox (versão $\ge$ 75.0.0), Google Chrome (versão $\ge$ 81.0.0) e Microsoft Edge (versão $\ge$ 5.0.0).

m. O sistema deverá disponibilizar uma página web que explica como navegar pelo site. A página deverá ser customizada com base nas páginas que o usuário pode acessar. Esta página de ajuda deverá ser acessível a partir de todas as outras páginas.

o. O sistema deverá ter interface com

* Uma base de dados relacional para informações dos jogos e suas avaliações.
* A engine de pesquisa (a ser adquirida).


# 7. COTS (Commercial Off-The-Shelf)

Os softwares que serão adquiridos para compor o sistema são:

* Tradutor do português para o inglês e do português para o espanhol.

* Engine de pesquisa.


# 8. Casos de uso


# Descrição do Cliente

## 8.1. Afiliação do cliente

**Nome do caso de uso:** Afiliar-se

**Resumo:** Usuário faz cadastro na página.

**Pré-condições:**
* Dados do usuário

**Pós-condições:**
* O usuário pode obter informações e realizar funções disponíveis para o seu nível de acesso.

**Fluxo principal:** 

1.	Usuário acessa o sistema;
2.	Sistema mostra as opções da tela inicial;
3.	Usuário seleciona a opção de cadastro;
4.	Sistema mostra formulário a ser preenchido;
5.	Usuário preenche formulário com os dados requeridos e envia;
6.	Sistema faz verificação dos campos, notifica confirmação;
7.	Usuário clica para continuar;
8.	Sistema redireciona para a tela da plataforma;


**Fluxos alternativos:**

#### (Preenchimento de dado(s) incompleto(s))
a)	Sistema exibe os dados que faltam preencher no formulário;
b)	Volta ao passo 4.

#### (Preenchimento de dado(s) inválidos(s))
a)	Sistema exibe os dados inválidos no formulário;
b)	Volta ao passo 4.



## 8.2. Usuário avalia jogos

**Nome do caso de uso:** Avaliar jogos

**Resumo:** Usuário faz avaliação de um jogo com um estrelas e/ou comentário.

**Pré-condições:**
* Usuário deve já deve ser cadastrado no sistema.

**Pós-condições:**
* A avaliação do usuário poderá ser visualizada por outros usuários.

**Fluxo principal:** 

1.	Usuário busca/acessa um jogo;
2.	Sistema exibe informações do jogo e algumas opções;
3.	Usuário seleciona opção de fazer avaliação do jogo;
4.	Sistema exibe uma tela onde o usuário pode fazer um comentário e avaliar com estrelas;
5.	Usuário faz preenchimento da avaliação com comentário e estrelas e seleciona para confirmar;
6.	Sistema verifica se as estrelas foram preenchidas e manda mensagem de confirmação;
7.	Sistema exibe a tela do jogo novamente;


**Fluxos alternativos:**

#### (Preenchimento de dado(s) incompleto(s))
a)	Sistema exibe que as estrelas devem ser preenchidas;
b)	Volta ao passo 4.


## 8.3. Usuário classifica avaliações

**Nome do caso de uso:** Classificar avaliações 

**Resumo:** Usuário classifica avaliações de outros usuários como úteis ou não.

**Pré-condições:**
* Usuário deve já deve ser cadastrado no sistema.

**Pós-condições:**
* A classificação do usuário poderá ser visualizada por outros usuários.

**Fluxo principal:** 

1.	Usuário busca/acessa um jogo;
2.	Sistema exibe informações do jogo e algumas opções;
3.	Usuário seleciona como útil ou não um comentário na página;
4.	Sistema manda mensagem de confirmação;


-----------------------------------------------------------------------

# Descrição do Administrador

## 8.1. Afiliação do administrador

**Nome do caso de uso:** Afiliar-se

**Resumo:** Administrador faz cadastro na página.

**Pré-condições:**
* Dados do administrador

**Pós-condições:**
* O administrador pode obter informações e realizar funções disponíveis para o seu nível de acesso.

**Fluxo principal:** 

1.	Administrador acessa o sistema;
2.	Sistema mostra as opções da tela inicial;
3.	Administrador seleciona a opção de cadastro;
4.	Sistema mostra formulário a ser preenchido;
5.	Administrador preenche formulário com os dados requeridos e envia;
6.	Sistema faz verificação dos campos, notifica confirmação;
7.	Administrador clica para continuar;
8.	Sistema redireciona para a tela da plataforma;


**Fluxos alternativos:**

#### (Preenchimento de dado(s) incompleto(s))
a)	Sistema exibe os dados que faltam preencher no formulário;
b)	Volta ao passo 4.

#### (Preenchimento de dado(s) inválidos(s))
a)	Sistema exibe os dados inválidos no formulário;
b)	Volta ao passo 4.

## 8.2. Administrador gera relatórios

**Nome do caso de uso:** Gerar relatórios

**Resumo:** Administrador gera relatórios com os dados dos jogos.

**Pré-condições:**
* Administrador deve estar cadastrado.

**Pós-condições:**
* O administrador terá um relatório com as informações solicitadas.

**Fluxo principal:** 

1.	Administrador realiza login no sistema;
2.	Sistema mostra as opções da tela inicial;
3.	Administrador seleciona opções de Gerar Relatório;
4.	Sistema solicita categorias e datas para filtrar no relatório;
5.	Administrador preenche as informações e envia;
6.	Sistema faz verificação dos campos, notifica confirmação;
7.	Administrador clica para continuar;
8.	Sistema gera relatório e exibe na tela;


**Fluxos alternativos:**

#### (Preenchimento de dado(s) incompleto(s))
a)	Sistema exibe que é necessário selecionar categoria e data para o relatório;
b)	Volta ao passo 4.

#### (Preenchimento de dado(s) inválidos(s))
a)	Sistema exibe os dados inválidos;
b)	Volta ao passo 4.



## 8.3. Administrador cadastra jogos

**Nome do caso de uso:** Cadastrar jogos

**Resumo:** Administrador cadastra novos jogos.

**Pré-condições:**
* Administrador deve estar cadastrado e deve existir pelo menos uma categoria.

**Pós-condições:**
* O administrador terá cadastrado um jogo.

**Fluxo principal:** 

1.	Administrador realiza login no sistema;
2.	Sistema mostra as opções da tela inicial;
3.	Administrador seleciona opções de Cadastrar Jogo;
4.	Sistema solicita preenchimento das informações do jogo e sua categoria em um formulário;
5.	Administrador preenche as informações do formulário e envia;
6.	Sistema faz verificação dos campos, notifica confirmação;
7.	Administrador clica para continuar;
8.	Sistema cadastra o jogo;


**Fluxos alternativos:**

#### (Preenchimento de dado(s) incompleto(s))
a)	Sistema exibe os dados que faltam preencher no formulário;
b)	Volta ao passo 4.

#### (Preenchimento de dado(s) inválidos(s))
a)	Sistema exibe os dados inválidos no formulário;
b)	Volta ao passo 4.


## 8.4. Administrador cadastra categoria

**Nome do caso de uso:** Cadastrar categoria

**Resumo:** Administrador cadastra nova categoria.

**Pré-condições:**
* Administrador deve estar cadastrado.

**Pós-condições:**
* O administrador terá cadastrado uma categoria.

**Fluxo principal:** 

1.	Administrador realiza login no sistema;
2.	Sistema mostra as opções da tela inicial;
3.	Administrador seleciona opções de Cadastrar Categoria;
4.	Sistema solicita nome da categoria;
5.	Administrador preenche o nome e envia;
6.	Sistema faz verificação do campo, notifica confirmação;
7.	Administrador clica para continuar;
8.	Sistema cadastra a categoria;


**Fluxos alternativos:**

#### (Preenchimento de dado(s) inválidos(s))
a)	Sistema exibe os dados inválidos no formulário;
b)	Volta ao passo 4.


# 9. Wireframes
Tela Inicial do Aplicativo:


> (em elaboração)


# 10. Diagrama de classes de domínio

> (em elaboração)
