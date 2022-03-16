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
