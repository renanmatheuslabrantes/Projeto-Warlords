# Projeto Warlords

Jogo de sobrevivência medieval em 3D. Esta é a **edição Godot para
Windows**, projeto leve e jogável, evoluindo na linha de versões
0.0.1, 0.0.2 e assim por diante. Uma edição Unreal, com combate
cadenciado estilo New World: Aeternum e foco medieval total, está em
desenvolvimento como projeto à parte.

Assets modelados no **Blender**: terreno com rio e floresta, castelo na
colina, kit de construção modular estilo Lego e mago jogável.

![Personagens do Projeto Warlords](docs/projeto-warlords-personagens.png)

## Baixar e jogar (Windows)

Baixe o **Projeto-Warlords-v0.0.2-Windows.zip** na página de
[Releases](../../releases), descompacte e abra `Projeto Warlords.exe`.
Não precisa instalar nada. Como o executável não tem assinatura digital,
o Windows SmartScreen pode avisar na primeira abertura: clique em
"Mais informações" e depois em "Executar assim mesmo".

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

O projeto Godot completo vai no arquivo **projeto-warlords-v0.0.2.zip**
da release. Para abrir: instale o Godot 4.8, importe a pasta do
projeto (a que contém `project.godot`) e aperte play.

Feito por Renan Matheus, com o Wesker.
