# Interface do Pixel Bros Racing

Consulte a [prévia do kit inicial](previa.png) e a [prévia dos complementos](previa_complementos.png).

## Arquivos

- [PNG](png/) reúne os elementos para o jogo. As variações dos botões ficam em [estados](png/estados/).
- [Fontes](fontes/) contém os originais editáveis no Aseprite. Cada um dos 25 novos PNGs tem um original com o mesmo nome.
- [Animações](animacoes/) reúne as folhas de sprites e as prévias em GIF.
- As capturas de [LAN](referencias/lan/), [multiplayer](referencias/multiplayer/), [opções](referencias/opcoes/) e [partida](referencias/partida/) mostram exemplos de uso no Godot.

## Complementos no Godot

Use filtro Nearest e StyleBoxTexture. Os textos são renderizados pelo jogo. Os ícones brancos recebem a cor do estado do botão.

| Peça | Dimensão em pixels | Margens da textura |
| --- | --- | --- |
| acao_destaque e acao_normal | 96 × 32 | 16 à esquerda e à direita, 0 nas demais |
| painel_menu e painel_hud | 80 × 48 | 16 em todos os lados |
| campo_texto | 80 × 30 | 10 em todos os lados |
| linha_piloto, linha_vazia e linha_local | 80 × 24 | 8 em todos os lados |
| icone_* | 16 × 16 | Tamanho natural |
| medalha_* | 18 × 20 | Tamanho natural |

Cada botão tem uma versão padrão e três variantes com os sufixos _foco, _pressionado e _desativado. No jogo, o contorno de foco por teclado e controle é independente do destaque ao passar o mouse.
