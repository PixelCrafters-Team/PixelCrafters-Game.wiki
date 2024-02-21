# Estilo de Código
Para o desenvolvimento do jogo CAT-me, iremos seguir o estilo de código utilizado pela Godot Engine, uma popular engine de jogo de código aberto, é bastante consistente e segue várias convenções de codificação para manter a legibilidade e a manutenção do código. Aqui estão algumas características do estilo de código da Godot para GDScript, que segue a convenção de estilo Python:

1. Indentação: O código é indentado usando quatro espaços.
2. Nomenclatura de variáveis: As variáveis são nomeadas usando snake_case. Por exemplo: my_variable, player_health, etc.
3. Nomenclatura de funções e métodos: As funções e métodos são nomeados usando PascalCase. Por exemplo: process_input(), move_character(), etc.
4. Comentários: Comentários são usados para explicar trechos de código complexos ou para fornecer documentação interna. Eles seguem a convenção de começar com # para comentários de uma linha e """ """ para comentários de várias linhas.
6. Convenções de estilo geral: A Godot Engine segue algumas convenções gerais de estilo de código, como manter linhas de código com no máximo 80-100 caracteres de comprimento para facilitar a leitura em telas menores. Além disso, é incentivada a modularidade do código e a reutilização de componentes sempre que possível.

Além disso, iremos utilizar do site GDRequest e Godot Docs para nos guiar com os padrões e boas práticas para o desenvolvimento do nosso jogo.

# Tecnologias Utilizadas
1. Godot: Uma engine de desenvolvimento de jogos de código aberto e gratuita.
2. GDScript: Linguagem de script utilizada na Godot para programação de jogos.
3. Visual Studio Code: Um editor de código-fonte gratuito e de código aberto desenvolvido pela Microsoft.
4. GIMP: Uma poderosa ferramenta de edição de imagens de código aberto.
5. Github: Uma plataforma de hospedagem de código-fonte e colaboração em projetos de software utilizando o sistema de controle de versão Git.
6. Audacity: Um software de edição de áudio gratuito e de código aberto, adequado para gravação, edição e mixagem de áudio.

# Ferramentas de Arte
1. Photoshop: Programa de edição gráfica que permite manipular imagens usando diversas ferramentas, como pincel, preenchimento, carimbo clone e rotação de objetos 3D. Uso previsto para criação e manipulação de texturas e aparência de objetos.
2. Aseprite: Ferramenta de criação de arte em pixel art, conhecida por sua interface intuitiva e recursos especializados para animação. Uso previsto para criação de animações detalhadas de personagens e objetos, bem como para criação de elementos de cenário em pixel art.
3. Canva: Plataforma de design gráfico online que oferece uma ampla variedade de ferramentas e recursos para criar documentos visuais, como apresentações, infográficos e documentos de design. Usado para criar documentos visuais relacionados ao jogo, como o Game Design Document (GDD), o Pitch e o Trailer. Ele oferece modelos e recursos para facilitar a criação de materiais visuais de alta qualidade, alinhados com a identidade visual do jogo.
4. Audacity: Editor de áudio para gravação, edição e mixagem de áudio. Uso previsto para edição, mixagem e gravação de efeitos sonoros e falas para o jogo.
5. Freesound: Plataforma online que oferece uma ampla variedade de músicas e efeitos sonoros. Essa plataforma será explorada para complementar a criação de arte e áudio originais do jogo.

# Time de desenvolvimento

O time de desenvolvimento do jogo Pixelvile é composto por quatro membros, cada um desempenhando um papel crucial no processo de criação do jogo. 
Componentes do time:
* Bianca Beppler Dullius
* Caroline Souza Camargo
* Gabriela Ribeiro
* Yasmin Souza Camargo

Abaixo estão as funções atribuídas a cada membro do time:
* Desenvolvimento de Mecânicas de Jogo: Bianca e Yasmin serão responsáveis por projetar e implementar as mecânicas de jogo, enquanto Caroline contribuirá com sugestões para garantir que as mecânicas estejam alinhadas com o estilo visual do jogo.
* Design e Criação de Níveis: Yasmin realizará o design dos níveis, com contribuições de Caroline para a criação dos elementos visuais dos cenários. Bianca e Gabriela serão responsáveis por garantir a integração técnica dos níveis no jogo, programando funcionalidades como detecção de colisão e interação de objetos.
* Criação de Arte Pixelada: Caroline será encarregada da criação de todos os sprites e elementos visuais pixelados do jogo, trabalhando em colaboração com Yasmin para garantir que os níveis sejam visualmente coesos e atraentes.
* Composição de Música e Efeitos Sonoros: Gabriela será responsável pela composição da trilha sonora do jogo, capturando a atmosfera futurista e tecnológica da cidade de Pixelvile. Além disso, ela criará efeitos sonoros para ações e eventos específicos do jogo, com feedback de Bianca para garantir que a música e os sons sejam integrados de forma eficaz no jogo.
* Testes e Resolução de Bugs: Todos os membros do time de desenvolvimento participarão dos testes do jogo, identificando bugs e sugerindo melhorias. Bianca, Caroline e Yasmin fornecerão feedback sobre a jogabilidade e a estética dos níveis. Gabriela testará a integração dos efeitos sonoros e da música no jogo.
* Documentação e Wiki: Todos os membros revisarão e atualizarão a documentação regularmente e garantir que ela esteja sempre atualizada.

# Objetos 2D

* Mapa: o mundo do jogo contém dois objetos que constituem o mapa da partida, sendo eles o centro de pesquisa e a praça central.
* Personagens: Estes são os elementos dinâmicos do jogo e que podem percorrer o mapa e colidir/interagir com outros objetos/personagens do mapa. A quantidade de objetos do tipo personagem pode váriar de 5 a 10 por partida. Há 6 variações de objetos do tipo personagem, sendo eles: Bola de pelos (gato malhado), Sombra (gato preto), Ronronante (gato amarelo), Sargento Canis (cachorro marrom), Estrela (cachorro branco) e Brutus (cachorro cinza). Cada um desses personagens possui uma habilidade especial (consultar GDD para mais informações sobre habilidades e design de personagens).

# Detecção de colisão

Detecção de colisão será feita em todos os personagens. Para os personagem que são cachorros, ao detectar colisão com algum dos personagem que são gatos, a habilidade de congelar deverá ser ativada.
As áreas de colisão do Mapa estão representadas nas imagens abaixo, sendo as àreas em vermelho representando os objetos do mapa e as áreas em verde representando paredes. Em roxo são locais de inicio de partida ou zonas de teletransporte.

![Pixel Crafters (1)](https://github.com/PixelCrafters-Team/PixelCrafters-Game/assets/53908180/6ea01fda-b984-4690-baed-df68af9c0064)
![Pixel Crafters](https://github.com/PixelCrafters-Team/PixelCrafters-Game/assets/53908180/61b22bd5-e444-4396-a521-28bd38198064)


# Lógica de Jogo
O jogo "Cat-ch Me" é uma adaptação digital e divertida da brincadeira de pega-pega congelar, onde gatos hackers e cachorros vigilantes competem para determinar quem é o mestre da brincadeira. A lógica de jogo abrange várias áreas essenciais para garantir uma experiência envolvente e equilibrada para os jogadores. A implementação bem-sucedida desses elementos de lógica de jogo garantirá uma experiência envolvente e dinâmica para os jogadores, incentivando a competição e a colaboração enquanto exploram o mundo de "Cat-ch Me". Abaixo estão os principais aspectos da lógica de jogo:

1. Sistema de Movimento
* Os jogadores controlarão os personagens usando o teclado.
* Os personagens serão capazes de se mover em todas as direções dentro do ambiente do jogo, utilizando animações fluídas para refletir os movimentos.

2. Sistema de Congelamento e Descongelamento
* Os cachorros vigilantes terão a capacidade de congelar os gatos hackers, enquanto os gatos poderão descongelar seus companheiros de equipe.
* Os personagens congelados serão temporariamente imobilizados e incapazes de se mover até serem descongelados.
* Um temporizador será implementado para controlar a duração do congelamento, garantindo uma jogabilidade equilibrada.

3. Sistema de Pontuação e Condições de Vitória
* Os jogadores receberão pontos com base em várias ações, como congelar oponentes, descongelar aliados ou alcançar objetivos específicos em cada nível.
* A vitória é conquistada se os jogadores do time dos Gatos conseguirem manter posse do objeto-chave, chamado Osso Quântico, até o término do tempo estipulado e nenhum membro do time estiver congelado, eles vencem. Por outro lado, se os jogadores do time dos Cachorros conseguirem capturar todos os Gatos e recuperar o Osso Quântico antes do fim do tempo, eles ganham a partida.
* O progresso e as pontuações dos jogadores serão exibidos em um HUD (Heads-Up Display) durante o jogo.

4. Habilidades Únicas dos Personagens
* Cada lado (gatos hackers e cachorros vigilantes) terá habilidades únicas que refletem suas características e objetivos no jogo.
* As habilidades dos personagens serão projetadas para equilibrar a jogabilidade e incentivar estratégias diferentes para cada equipe.
* Um sistema de recarga será implementado para garantir que as habilidades dos personagens não sejam usadas excessivamente.

5. Obstáculos e Interatividade
* O ambiente do jogo estará repleto de obstáculos, como paredes, e outros elementos de cenário que os jogadores deverão contornar ou usar a seu favor.
* Elementos interativos, como portais que abrem atalhos, serão incorporados para adicionar profundidade à jogabilidade.

6. Balanceamento de Jogabilidade
* O jogo será testado extensivamente para garantir que a jogabilidade seja equilibrada e justa para ambas as equipes.
* A dificuldade aumentará progressivamente à medida que os jogadores avançam nos níveis, proporcionando um desafio crescente.

# Terrenos e configurações de cena
A criação dos terrenos e configurações de cena desempenha um papel fundamental na construção do mundo do jogo "Cat-ch Me" e na definição dos desafios enfrentados pelos jogadores. Nesta seção do TDD, detalharemos os diferentes ambientes do jogo, desde o altamente protegido Centro de Pesquisa até a pacífica, mas potencialmente perigosa, Praça Central. Cada cena será cuidadosamente projetada e configurada para oferecer uma experiência imersiva e envolvente, enquanto os jogadores exploram e competem pela posse do artefato crucial, o Osso Quântico. Vamos agora examinar em detalhes os terrenos e configurações de cena para cada localização no jogo.

1. Centro de Pesquisa
* O Centro de Pesquisa será representado por uma cena específica, que incluirá laboratórios, corredores, salas de controle e outras áreas relacionadas à alta tecnologia.
* Os terrenos dentro do Centro de Pesquisa serão projetados com elementos futuristas, como pisos metálicos e equipamentos científicos.
* Serão adicionados obstáculos como barreiras de segurança, portas eletrônicas e áreas restritas para aumentar a sensação de proteção e segredo em torno do local.

2. Praça Central
* A Praça Central será representada por outra cena, com um ambiente mais aberto e natural, incluindo árvores, bancos, fontes de água e áreas de lazer.
* Os terrenos na Praça Central serão projetados com elementos urbanos e naturais, como calçadas, grama, canteiros de flores e áreas pavimentadas.
* Serão adicionados obstáculos como bancos, árvores e fontes de água, que podem ser utilizados tanto como abrigo quanto como obstáculos a serem contornados durante o jogo.

3. Integração de Terrenos e Configurações de Cena:
* Cada cena será projetada e configurada utilizando o editor de mapa da Godot Engine, garantindo uma disposição coesa e lógica dos terrenos e elementos de cena.
* A transição entre as cenas do Centro de Pesquisa e da Praça Central será suave, proporcionando uma experiência contínua aos jogadores enquanto exploram os diferentes ambientes do jogo.

4. Detalhes de Cenário e Interatividade
* Detalhes visuais serão adicionados às cenas para enriquecer o ambiente e tornar a experiência mais imersiva, incluindo efeitos de partículas, iluminação dinâmica e animações de fundo.
* Elementos interativos, como portais que abrem atalhos, serão implementados para aumentar a interatividade e o envolvimento dos jogadores com o mundo do jogo.

# Efeitos Visuais
Os efeitos visuais desempenham um papel essencial na criação da atmosfera e na imersão dos jogadores no mundo vibrante e dinâmico de "Cat-ch Me". Nesta seção do TDD, exploraremos os diversos efeitos visuais que serão implementados para realçar a experiência de jogo e torná-la mais cativante para os jogadores. Desde efeitos de partículas que adicionam detalhes dinâmicos ao ambiente até animações que destacam as habilidades únicas dos personagens, cada elemento visual foi cuidadosamente planejado para oferecer uma experiência visualmente deslumbrante. Vamos agora examinar em detalhes os efeitos visuais que serão incorporados ao jogo.

1. Efeitos de Habilidades dos Personagens
* Cada habilidade especial dos personagens será acompanhada por efeitos visuais distintos para tornar suas ações mais visíveis e impactantes.
* Por exemplo, ao utilizar a habilidade de teletransporte, o personagem poderá ser envolvido em um efeito de partículas brilhantes ou desaparecer em uma nuvem de fumaça antes de reaparecer em outro local

2 .Iluminação Dinâmica
* A iluminação das cenas será ajustada dinamicamente para refletir as condições de jogo, como mudanças no clima ou ações dos jogadores.
* Efeitos de luz serão utilizados para destacar áreas importantes, como o artefato Osso Quântico no Centro de Pesquisa ou pontos de interesse na Praça Central.

3. Transições de Cena
* Transições suaves entre cenas serão implementadas, utilizando efeitos visuais como fades, dissolves ou animações de transição para manter a fluidez da jogabilidade e a imersão dos jogadores.

4. Feedback Visual de Ações do Jogador
* Efeitos visuais serão utilizados para fornecer feedback imediato das ações dos jogadores, como flashes de luz ao acertar um oponente ou indicadores de habilidades recarregadas.
