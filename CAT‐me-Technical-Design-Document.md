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


# Física do Jogo
A física desempenha um papel fundamental no jogo "CAT-me", fornecendo interações realistas entre os elementos do ambiente e os personagens. Em "CAT-me", será proporcionado uma experiência de jogo autêntica.Abaixo estão os principais aspectos da física implementada no jogo:

1. Movimento e Colisões:

* A movimentação dos personagens, tanto os Gatinhos Hackers quanto os Cachorros Vigilantes da Rede, é governada por um sistema de física preciso, proporcionando uma sensação fluida e responsiva durante a jogabilidade.
* As colisões entre os personagens e os obstáculos no ambiente são calculadas de acordo com as leis da física, garantindo que as interações sejam realistas e previsíveis.

2. Impulso:
* Os personagens podem receber impulso de várias fontes, como habilidades especiais ou interações com objetos do ambiente. Esses impulsos são calculados com base na física do jogo para garantir um comportamento consistente e crível.

3. Interação com Objetos do Ambiente:
* Os personagens podem interagir com objetos no ambiente, como alavancas e interruptores. Essas interações são baseadas em simulações físicas, permitindo que os jogadores resolvam quebra-cabeças e superem obstáculos de maneiras criativas.
* Os objetos do ambiente também podem reagir ao contato dos personagens, movendo-se ou ativando mecanismos conforme as leis da física.

4. Simulação de Movimento de Massa:
* Os personagens e objetos do jogo têm massa simulada, afetando sua inércia e resistência ao movimento. Isso adiciona uma camada extra de realismo ao movimento e às colisões, proporcionando uma experiência de jogo mais imersiva.
* A física da massa também influencia a dinâmica dos quebra-cabeças e desafios do jogo, exigindo que os jogadores considerem o peso e a força dos objetos ao resolver problemas.

5. Efeitos Visuais e Sonoros:
A física do jogo também contribui para os efeitos visuais e sonoros, como partículas de poeira ao colidir com o chão, destroços voando após uma explosão ou sons de impacto quando os personagens interagem com objetos.
* Esses efeitos são sincronizados com as simulações físicas do jogo, adicionando imersão e feedback sensorial aos jogadores enquanto exploram o mundo do jogo.

# Iterações
Iterações:

As iterações no desenvolvimento do jogo "CAT-me" são períodos de trabalho onde as equipes se concentram em completar um conjunto específico de tarefas para alcançar objetivos pré-definidos. Essas iterações são fundamentais para o progresso contínuo do projeto e para garantir que cada aspecto do jogo seja desenvolvido de forma eficiente e com alta qualidade. 

1. Preparação Inicial

1.1 Objetivos:
*Configurar o ambiente de desenvolvimento.
*Estabelecer a estrutura do projeto na Godot Engine.
*Realizar reuniões iniciais para definir papéis e responsabilidades da equipe.

1.2 Tarefas:
*Configurar o repositório do projeto no GitHub.
*Instalar e configurar as ferramentas de desenvolvimento, incluindo a Godot Engine e o Visual Studio Code.
*Criar o esboço inicial do design de personagens e ambientes.
*Realizar reuniões de equipe para discutir o escopo do projeto e definir metas para as próximas iterações.

2. Desenvolvimento de Mecânicas Básicas

2.1 Objetivos:
* Implementar as mecânicas de movimento básicas dos personagens.
* Estabelecer interações básicas entre os personagens e o ambiente.
* Desenvolver o sistema de habilidades especiais dos personagens.

2.2 Tarefas:
* Implementar o movimento dos personagens usando a física da Godot Engine.
* Configurar colisões básicas entre os personagens e os obstáculos do ambiente.
* Desenvolver e integrar habilidades especiais para os Gatinhos Hackers e os Cachorros Vigilantes da Rede.
* Testar e ajustar as mecânicas de movimento e habilidades para garantir jogabilidade fluida.

3. Construção do Ambiente e Níveis Iniciais

3.1 Objetivos:
* Criar os primeiros ambientes e níveis do jogo.
* Integrar os elementos de cenário e os objetos interativos.
* Testar a progressão e a dificuldade dos níveis iniciais.

3.2 Tarefas:
* Projetar e construir os ambientes iniciais, como a praça central e centro de pesquisa.
* Adicionar obstáculos, plataformas e objetos interativos aos níveis.
* Configurar eventos e desafios nos níveis para manter os jogadores engajados.
* Realizar testes de jogabilidade para avaliar a progressão e a dificuldade dos níveis.

4. Polimento e Refinamento

4.1 Objetivos:
* Polir gráficos, animações e efeitos sonoros.
* Corrigir bugs e problemas de desempenho identificados nos testes anteriores.
* Ajustar a jogabilidade com base no feedback dos testadores.

4.2 Tarefas:
* Refinar as animações de movimento dos personagens.
* Ajustar os elementos de cenário e os objetos interativos para garantir uma experiência imersiva.
* Corrigir bugs e otimizar o desempenho do jogo em diferentes dispositivos.
* Incorporar feedback dos testadores para aprimorar a jogabilidade e a diversão.

5. Finalização e Lançamento

5.1 Objetivos
* Preparar o jogo para lançamento.
* Criar materiais promocionais e de marketing.
* Realizar testes finais e correções antes do lançamento oficial.

5.2 Tarefas:
* Preparar builds finais do jogo para as plataformas desejadas.
* Criar trailers, capturas de tela e outros materiais promocionais.

# Estrutura da Árvore do Jogo

![estrutura da arvore](https://github.com/PixelCrafters-Team/PixelCrafters-Game/assets/53908180/8d8aaf9b-8363-45fa-ac16-0a7d3d417f58)

# Classificação de Gameplay

* Gênero: Ação, Multiplayer
* Mecânica de Jogo: Corrida, Perseguição
* Por Temporalidade: Multiplayer
* Público-Alvo: Juvenil, Familiar
* Complexidade: Casual

# Rede de Áudio
No jogo "CAT-me", a rede de áudio desempenha um papel significativo na criação de uma atmosfera imersiva e emocionante para os jogadores. A transmissão eficaz de efeitos sonoros, trilhas sonoras e feedbacks do jogo ainda é essencial para garantir uma experiência de jogo coesa e envolvente. Este tópico abordará a implementação da rede de áudio no jogo, incluindo a sincronização de áudio, otimização de rede e integração com as mecânicas do jogo.

1. Sincronização de Áudio:
* Latência: Gerenciamento da latência de áudio para garantir que os efeitos sonoros e trilhas sonoras sejam reproduzidos de forma sincronizada e sem atrasos perceptíveis.
* Coerência: Sincronização adequada entre eventos de áudio e eventos de jogo para manter a coesão da experiência sonora e visual do jogo.

2. Otimização de Rede de Áudio:
* Largura de Banda: Utilização eficiente da largura de banda de rede para transmitir dados de áudio sem sobrecarregar a conexão.
* Compressão de Dados: Implementação de técnicas de compressão de áudio para reduzir o tamanho dos dados transmitidos, sem comprometer a qualidade do som.

3. Integração com Mecânicas do Jogo:
* Feedback Sonoro: Uso de efeitos sonoros para fornecer feedback imediato das ações dos jogadores, como movimentos, interações e eventos importantes.
* Ambientação: Integração de trilhas sonoras e efeitos sonoros para criar uma atmosfera imersiva que complementa as mecânicas e a temática do jogo.

# Plataforma e Requirimentos

Requisitos Mínimos:

* Sistema Operacional: Windows 7 SP1+, macOS 10.12+, Ubuntu 16.04+ ou uma distribuição Linux equivalente
* Processador: Processador Dual Core de 1.6 GHz
* Memória: 1 GB de RAM
* Gráficos: Placa de vídeo com suporte a OpenGL ES 3.0
* Armazenamento: 250 MB de espaço disponível em disco
* Conexão à Internet: Conexão de banda larga

Requisitos Recomendados:

* Sistema Operacional: Windows 10, macOS 10.15+
* Processador: Processador Quad Core de 2.0 GHz
* Memória: 2 GB de RAM
* Gráficos: Placa de vídeo dedicada com suporte a OpenGL ES 3.0
* Armazenamento: 500 MB de espaço disponível em disco
* Conexão à Internet: Conexão de banda larga

# Diagramas de Auto Nível para Ilustrar o Design do Software

1. Diagrama de Implementação

![Diagrama de implementação](https://github.com/PixelCrafters-Team/PixelCrafters-Game/assets/53908180/d7ea1357-128c-44b0-afd7-11c6494312d2)

2.  Diagrama de caso de Uso

![Pixel Crafters](https://github.com/PixelCrafters-Team/PixelCrafters-Game/assets/53908180/e0be5ed3-be14-4bdb-a81f-55a6765fb692)


