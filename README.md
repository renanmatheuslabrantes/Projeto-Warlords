# Projeto Warlords

Jogo de sobrevivência medieval em 3D. Esta é a **edição Godot para
Windows**, projeto leve e jogável, evoluindo na linha de versões
0.0.1, 0.0.2 e assim por diante. Uma edição Unreal, com combate
cadenciado estilo New World: Aeternum e foco medieval total, está em
desenvolvimento como projeto à parte.

Assets modelados no **Blender**: terreno com rio e floresta, cidade medieval,
kit de construção modular estilo Lego e personagens jogáveis.

![Personagens do Projeto Warlords](docs/projeto-warlords-personagens.png)

## Jogar no navegador

Sem baixar nada:
[renanmatheuslabrantes.github.io/Projeto-Warlords](https://renanmatheuslabrantes.github.io/Projeto-Warlords/)

Recomendado no PC, com mouse e teclado. O primeiro carregamento
baixa cerca de 64 MB.

## Baixar e jogar (Windows)

Baixe o **Projeto-Warlords-v0.0.5.2-Windows.zip** na página de
[Releases](../../releases), descompacte e abra `Projeto Warlords.exe`.
Não precisa instalar nada. Como o executável não tem assinatura digital,
o Windows SmartScreen pode avisar na primeira abertura: clique em
"Mais informações" e depois em "Executar assim mesmo".

## Novidades da 0.0.5.2

- **Cidade Pedra Alta refeita**, inspirada em Lumbridge: praça com
  fonte, torre senhorial, capela, mercado, forja, banco, taverna,
  moinho, rio com ponte de pedra e caminhos ligando tudo.
- **18 NPCs alocados** com nome, função, fala e rotina pela cidade.
- **Personagens mais humanos**: proporções de adulto, rosto, pescoço,
  cotovelo, mãos, joelho e pés, roupa por classe e gênero.
- **14 gatos visíveis** na casa da Gih, dentro e no quintal.
- Pernas corrigidas sem giro acumulado e som refeito em 16 bits,
  com volume geral ajustável no pause.

![Cidade nova](docs/projeto-warlords-cidade-nova-geral-0.0.5.2.png)

![Praça e fonte](docs/projeto-warlords-cidade-nova-praca-fonte-0.0.5.2.png)

![Personagens](docs/personagens-frente.png)

![Gatos da Gih](docs/projeto-warlords-gatos-dentro-0.0.5.2.png)

## Novidades da 0.0.5.1

- **Landscape refeito**: pedras achatadas com base enterrada e musgo,
  anel selvagem com cor por inclinação e afloramento de pedra, árvores
  assentadas e ruínas no chão local.
- **Casas interativas e entrávies**: as 8 casas de Pedra Alta, a casa
  da Gih e a casa da base com porta que abre no F, interior mobiliado,
  lareira acesa e lacunas preenchidas, forro, empenas, beirais e
  janelas com vidro.
- **Caminhada em 6 passos**: movimento suave, pegadas que somem, som
  de passos com variação de tom e foot IK acompanhando o terreno.

![Cidade Pedra Alta](docs/projeto-warlords-lacunas-depois-cidade-fora.png)

![Interior de casa](docs/projeto-warlords-lacunas-depois-cidade-dentro.png)

![Casa da Gih por dentro](docs/projeto-warlords-lacunas-depois-gih-dentro.png)

![Anel selvagem](docs/projeto-warlords-landscape-depois-anel.png)

## Novidades da 0.0.5

- **Três classes e dois gêneros**: mago, guerreiro e arqueiro, com
  escolha no novo jogo e troca no pause.
- **Menu inicial e pause de verdade**: Continuar ou Novo Jogo, atributos,
  inventário, tutorial organizado e remapeamento de controles.
- **Cidade Pedra Alta** jogável, com moradores, mercado e ferreiro.
- **Casa da Gih cheia de gatos**: quest repetível a cada 30 minutos para
  caçar o Wyzel e cobrar o dinheiro que ele deve a ela, mesmo de dia.
- **Mapa dobrado, sem castelo**: 480x480 m, com a Colina das Ruínas onde
  ficava o castelo e um anel de terras selvagens ao redor.
- Construção com 39 peças, loja de moedas, NPCs melhores, terror dos
  lobos à noite, VFX de outono próprios e floresta sem árvores cópia.

![Menu inicial](docs/projeto-warlords-menu-inicial-0.0.5.png)

![Cidade Pedra Alta](docs/projeto-warlords-cidade-0.0.5.png)

![Casa da Gih e dos gatos](docs/projeto-warlords-casa-gih-gatos-0.0.5.png)

![Classes e gêneros](docs/projeto-warlords-classes-0.0.5.png)

## Novidades da 0.0.4.1

- **Navegador otimizado**: perfil leve automático na versão web, com
  resolução 3D dinâmica, sombras e partículas mais leves e distâncias
  de detalhe menores. Tecla **O** alterna qualidade
  Automático/Alto/Leve em qualquer plataforma.

## Novidades da 0.0.4

Atualização só do **Kamos**:

- **NPC de dia**: Kamos, o Cavalheiro das Mil Conquistas, espera perto
  da base com diálogo e a missão **A lembrança desaparecida**.
  Devolver a carta rende o **Anel das Mil Conquistas**, com mais mana
  e regeneração.
- **Boss da Terceira Noite**: Kamos, o Desejo Proibido, Rei dos
  Corações Partidos. Duelo mágico cadenciado com feitiços anunciados:
  **Rosa de Sangue**, **Olhar Hipnótico**, **Coração Partido** com
  espectros e **Charme Irresistível**. Abaixo de 40% de vida, a
  **Última Conquista** transforma a arena em salão encantado.
- **Escudo mágico do jogador**: segurar **E** fora do modo construção
  bloqueia os feitiços e devolve a Rosa de Sangue.
- Recompensas: título **Aquele que Sobreviveu ao Charme** e visual do
  Rei dos Corações Partidos para o mago, alternável com **L**.

![Kamos, o Desejo Proibido](docs/projeto-warlords-kamos.png)

![Kamos NPC de dia](docs/projeto-warlords-kamos-npc.png)

## Novidades da 0.0.3.1

- **Intro musical**: a tela do O Covil Games Studio agora tem música
  em loop enquanto espera você apertar uma tecla ou clicar para entrar.

## Novidades da 0.0.3

- **Boss da Primeira Noite: Wyzel, o Arqueiro Monobola.** Goblin alto,
  magro e careca, de olho único enorme, arco grande e barra de vida de
  boss. Ele mantém distância, mira com aviso antes de atirar, manda
  rajada de flechas, joga a granada gritando "olha a monbola", provoca
  com "ha! gastou 500 reais pra isso ?" e, ao cair, se despede com
  "Já volto minha mulher tá me chamando".
- **Ataque de gelo do mago** (Q ou botão do meio): lança de gelo com
  rastro de neve que congela inimigos comuns e deixa o Wyzel lento.
- **Floresta viva**: árvores cada uma diferente, cores de outono, luz
  filtrada pelas copas, folhas caídas, musgo e samambaias, caminho de
  pedra antiga rachada, chuva com sol e poças, raios de sol entre as
  copas, pássaros, borboletas e um coelho que foge do jogador.
- **Otimização**: colisão contínua dos projéteis, limite de vozes de
  som, shaders pré-compilados atrás da tela de apresentação, pooling,
  LOD, grade espacial, culling e animação distante simplificada.

![Wyzel, o Arqueiro Monobola](docs/projeto-warlords-wyzel.png)

![Floresta viva](docs/projeto-warlords-floresta.png)

![Ataque de gelo](docs/projeto-warlords-gelo.png)

## Novidades da 0.0.2

- Tela de apresentação do **O Covil Games Studio** ao abrir o jogo,
  com fade suave e opção de pular com clique ou tecla.

![Tela de apresentação](docs/projeto-warlords-splash.png)

## Novidades da 0.0.1

- Novo mago jogável detalhado, de manto azul e cajado com cristal.
- Goblin, lobo e esqueleto redesenhados, com mais detalhe e olhos
  brilhantes.
- Passe gráfico completo: céu com nuvens procedurais, rio ondulando e
  refletindo o céu, sombras suaves, partículas de pólen e vagalumes,
  brasas, fumaça, feixes de luz no entardecer e correção de cor por
  fase do dia.
- Versão exibida no HUD e na ajuda, com CHANGELOG no projeto.

![Entardecer com feixes de luz](docs/projeto-warlords-grafico-entardecer.png)

![Noite com tochas e vagalumes](docs/projeto-warlords-grafico-noite.png)

## O jogo

- **Mago jogável** em terceira pessoa (tecla V alterna para primeira
  pessoa), com cajado de cristal azul.
- **Coleta**: derrube árvores para madeira e quebre rochas para pedra.
- **Construção modular**: peças de madeira, pedra, palha e ferro
  encaixando num grid de 3 metros, com custo de recursos e save
  automático.
- **Dia e noite**: ciclo completo com amanhecer, entardecer e noite com
  lua e estrelas. Tochas e fogueira acendem ao escurecer.
- **Inimigos à noite**: goblins, lobos e esqueletos em ondas, cada
  noite mais fortes.
- **Sobrevivência**: vida, fome e mana; frutas, maçãs e carne assada
  na fogueira; contador de noites sobrevividas.

## Controles

| Tecla | Ação |
|---|---|
| WASD + mouse | Andar e olhar |
| Shift / Espaço | Correr / pular |
| V | Primeira / terceira pessoa |
| Clique esquerdo | Coletar ou atacar |
| Botão direito | Ataque do cajado |
| Q / botão do meio | Ataque de gelo |
| E (segurar) | Escudo mágico |
| L | Visual do Rei dos Corações Partidos |
| O | Qualidade Automático/Alto/Leve |
| B | Modo construção |
| Q/E, R, T/G | Trocar, girar e ajustar a peça |
| F | Porta, fruta ou assar carne |
| 1 / 2 / 3 | Comer fruta / maçã / carne assada |
| C | Modo criativo |
| M | Desfoque de movimento liga/desliga |
| N | Avançar o tempo |
| F5 / F9 | Salvar / recarregar |
| H | Ajuda dentro do jogo |

## Código-fonte

O projeto Godot completo vai no arquivo **projeto-warlords-v0.0.5.2.zip**
da release. Para abrir: instale o Godot 4.8, importe a pasta do
projeto (a que contém `project.godot`) e aperte play.

Feito por Renan Matheus, com o Wesker.
