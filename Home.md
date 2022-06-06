http://goodbrowsergamess.herokuapp.com/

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