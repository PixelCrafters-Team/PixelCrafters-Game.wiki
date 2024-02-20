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
* Objetos do mapa: São os elementos estáticos do jogo. No nosso jogo teremos árvores, arbustos, bancos e pedras que serão objetos colocados na praça central; e teremos paredes, mesas, cadeiras, escadas e portais de teletransporte como objetos 2D que serão parte do centro de pesquisa. 

///// pegar imagens dos mapas e onde vai ficar cada obj
//// pegar img dos personagens

* Personagens: Estes são os elementos dinâmicos do jogo e que podem percorrer o mapa e colidir/interagir com outros objetos/personagens do mapa. A quantidade de objetos do tipo personagem pode váriar de 5 a 10 por partida. Há 4 variações de objetos do tipo personagem, sendo eles: Bola de pelos (gato malhado), Sombra (gato preto), Ronronante (gato amarelo) e Cachorro (cachorro caramelo). Cada um desses personagens possui uma habilidade especial (consultar GDD para mais informações sobre habilidades).

# Detecção de colisão

