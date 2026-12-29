# Interface do Pixel Bros Racing

Consulte a [prévia do kit inicial](previa.png) e a [prévia dos complementos](previa_complementos.png).

## Arquivos

- [PNG](png/) reúne os elementos para o jogo. As variações dos botões ficam em [estados](png/estados/).
- [Fontes](fontes/) contém os originais editáveis no Aseprite. Os PNGs dos complementos e do pódio LAN têm originais com o mesmo nome.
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

## Pódio do lobby LAN

O painel “Seu kart” usa as peças com o prefixo `podio_lan_`. Veja a [prévia do Foguete](referencias/lan/podio/kart_01.png) ou compare as [oito seleções de kart](referencias/lan/podio/).

| Componente | Tamanho em pixels | Uso |
| --- | --- | --- |
| [podio_lan_esquerdo](png/podio_lan_esquerdo.png) · [Aseprite](fontes/podio_lan_esquerdo.aseprite) | 60 × 62 | Base esquerda para o kart anterior |
| [podio_lan_central](png/podio_lan_central.png) · [Aseprite](fontes/podio_lan_central.aseprite) | 112 × 104 | Base central para o kart selecionado |
| [podio_lan_direito](png/podio_lan_direito.png) · [Aseprite](fontes/podio_lan_direito.aseprite) | 60 × 48 | Base direita para o próximo kart |
| [podio_lan_grade](png/podio_lan_grade.png) · [Aseprite](fontes/podio_lan_grade.aseprite) | 260 × 42 | Piso em perspectiva |
| [podio_lan_luz](png/podio_lan_luz.png) · [Aseprite](fontes/podio_lan_luz.aseprite) | 184 × 132 | Refletor e feixe de luz |
| [podio_lan_sombra](png/podio_lan_sombra.png) · [Aseprite](fontes/podio_lan_sombra.aseprite) | 48 × 6 | Sombra de contato dos karts |
| [podio_lan_velocidade](png/podio_lan_velocidade.png) · [Aseprite](fontes/podio_lan_velocidade.aseprite) | 10 × 10 | Ícone de velocidade |
| [podio_lan_aceleracao](png/podio_lan_aceleracao.png) · [Aseprite](fontes/podio_lan_aceleracao.aseprite) | 10 × 10 | Ícone de aceleração |
| [podio_lan_controle](png/podio_lan_controle.png) · [Aseprite](fontes/podio_lan_controle.aseprite) | 10 × 10 | Ícone de controle |
| [podio_lan_barra_fundo](png/podio_lan_barra_fundo.png) · [Aseprite](fontes/podio_lan_barra_fundo.aseprite) | 60 × 8 | Fundo da barra de atributos |
| [podio_lan_barra_carga](png/podio_lan_barra_carga.png) · [Aseprite](fontes/podio_lan_barra_carga.aseprite) | 60 × 8 | Preenchimento da barra de atributos |

Use o filtro Nearest. Sobreponha a carga ao fundo da barra de dez segmentos. Para cada atributo, compare o valor do kart selecionado com o maior valor entre os karts disponíveis. O jogo fornece o nome e os valores pelo catálogo.
