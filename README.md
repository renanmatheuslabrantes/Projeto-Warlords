# Projeto Warlords

Jogo de sobrevivência medieval em 3D feito no **Godot 4**, com todos os
assets modelados no **Blender**: terreno com rio e floresta, castelo na
colina, kit de construção modular estilo Lego e um mago cinzento jogável.

![Projeto Warlords de dia](docs/projeto-warlords-dia.png)

## Baixar e jogar (Windows)

Baixe o **Projeto-Warlords-Windows.zip** na página de
[Releases](../../releases), descompacte e abra `Projeto Warlords.exe`.
Não precisa instalar nada. Como o executável não tem assinatura digital,
o Windows SmartScreen pode avisar na primeira abertura: clique em
"Mais informações" e depois em "Executar assim mesmo".

## O jogo

- **Mago jogável** em terceira pessoa (tecla V alterna para primeira
  pessoa), com cajado de cristal azul e animação procedural.
- **Coleta**: derrube árvores para madeira e quebre rochas para pedra.
- **Construção modular**: 16 peças (paredes, portas, grades de ferro,
  escadas, telhados de palha, tocha, fogueira) encaixando num grid de
  3 metros, com custo de recursos e save automático.
- **Dia e noite**: ciclo completo com amanhecer, entardecer e noite com
  lua e estrelas. Tochas e fogueira acendem ao escurecer.
- **Inimigos à noite**: goblins, lobos e esqueletos em ondas, cada noite
  mais fortes. Defenda a base com o projétil mágico do cajado.
- **Sobrevivência**: vida, fome e mana; frutas, maçãs e carne assada
  na fogueira; contador de noites sobrevividas.

![Combate noturno](docs/projeto-warlords-combate.png)

![Noite com tochas acesas](docs/projeto-warlords-noite.png)

## Controles

| Tecla | Ação |
|---|---|
| WASD + mouse | Andar e olhar |
| Shift / Espaço | Correr / pular |
| V | Primeira / terceira pessoa |
| Clique esquerdo | Coletar ou magia no inimigo |
| Botão direito | Projétil mágico |
| B | Modo construção |
| Q/E, R, T/G | Trocar, girar e ajustar a peça |
| F | Porta, fruta ou assar carne |
| 1 / 2 / 3 | Comer fruta / maçã / carne assada |
| C | Modo criativo |
| N | Avançar o tempo |
| F5 / F9 | Salvar / recarregar |
| H | Ajuda dentro do jogo |

## Código-fonte

O projeto Godot completo vai no arquivo **projeto-warlords.zip** da
release. Para abrir: instale o Godot 4.8, importe a pasta do projeto
(a que contém `project.godot`) e aperte play. A estrutura é:

```
scenes/main.tscn    cena principal
scripts/main.gd     mundo, construção, coleta, inimigos, save, dia/noite
scripts/player.gd   mago jogável, câmeras e animação
assets/             terreno, castelo, kit modular e personagem (.glb)
```

## Como foi feito

Terreno procedural com rio, caminho e cerca de 1.900 árvores e rochas;
castelo medieval com vilarejo; kit de 42 peças modulares com texturas
de pedra, madeira, palha e ferro geradas por código; personagem e
inimigos low-poly. Tudo modelado por scripts Python no Blender e
montado no Godot com GDScript.

Feito por Renan Matheus, com o Wesker.
