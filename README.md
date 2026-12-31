# Banco de sprites

Os recursos do jogo ficam em [sprites](sprites/) e o kit de interface em [telas/interface](telas/interface/).

| Categoria | Conteúdo |
| --- | --- |
| [Cenário](sprites/cenario/) | Arquibancada, árvores, grama, placas e proteções |
| [Cidade Noturna](sprites/cenario/cidade_noturna/) | Sinalização, iluminação, painéis de neon e fachadas da pista |
| [Karts](sprites/karts/) | Seis estados de movimento e direção |
| [Kit de interface](telas/interface/) | Botões, ícones, painéis, medalhas, [pódio LAN](telas/interface/referencias/lan/podio/) e fontes do Aseprite |
| [Menus e slider](sprites/interface/) | Fundo do menu inicial, menu de escolha e slider |
| [Itens comuns](sprites/itens/comuns/) | Caixa de itens e slot vazio |
| [Chupeta com mel](sprites/itens/chupeta_com_mel/) | Item, abertura da caixa e slot |
| [Escudo](sprites/itens/escudo/) | Seis folhas de animação do item e da barreira |
| [Guanxim 32 × 32](sprites/itens/guanxim/) | Sete folhas de animação |
| [Guanxim 96 × 96](sprites/itens/guanxim/96x96/) | Salto, ciclo preso na tela e queda |
| [Míssil](sprites/itens/missil/) | Seis folhas de animação do item, lançamento, voo e explosão |
| [Nitro](sprites/itens/nitro/) | Seis folhas de animação |
| [Óleo](sprites/itens/oleo/) | Cinco folhas de animação |

A pasta [arquivo/itens](arquivo/itens/) preserva as cinco cópias da antiga pasta `sprites/items`. Para evitar importações duplicadas, use os arquivos de `sprites/itens`.

## Como usar as animações

Escudo, Guanxim de 32 × 32 px, Míssil, Nitro e Óleo têm uma imagem completa na raiz de cada item. Ao lado dela, as folhas horizontais seguem a ordem original das animações. O número vem depois do nome do item. Leia os quadros de 32 × 32 px da esquerda para a direita.

Para o Escudo, reproduza a [ativação](sprites/itens/escudo/escudo_04_barreira_ativar_spritesheet.png) uma vez, repita o [ciclo da barreira](sprites/itens/escudo/escudo_05_barreira_loop_spritesheet.png) enquanto a proteção estiver ativa e encerre com o [fim da barreira](sprites/itens/escudo/escudo_06_barreira_fim_spritesheet.png). As três etapas têm 6, 12 e 6 quadros, respectivamente.

Para o Míssil, reproduza os 6 quadros do [lançamento](sprites/itens/missil/missil_04_lancamento_spritesheet.png), repita os 8 quadros de [voo](sprites/itens/missil/missil_05_voo_loop_spritesheet.png) e, no impacto, exiba os 10 quadros da [explosão](sprites/itens/missil/missil_06_explosao_spritesheet.png).

Por exemplo, [a ignição do nitro](sprites/itens/nitro/nitro_04_fogo_ignicao_spritesheet.png) tem dez quadros. Para repetir o fogo depois da ignição, use [fogo em loop](sprites/itens/nitro/nitro_05_fogo_loop_spritesheet.png).

Para o Óleo, reproduza [o espalhamento](sprites/itens/oleo/oleo_04_espalhando_spritesheet.png) uma vez e repita [o ciclo da poça](sprites/itens/oleo/oleo_05_poca_loop_spritesheet.png) enquanto ela estiver na pista. Cada etapa tem 12 quadros.

### Guanxim de 96 × 96 px

A [folha completa](sprites/itens/guanxim/96x96/guanxim_96x96_completo.png) tem 10 colunas e 5 linhas. Leia os quadros da esquerda para a direita e de cima para baixo.

| Animação | Quadros | Linhas na folha completa |
| --- | ---: | --- |
| [Salto na tela](sprites/itens/guanxim/96x96/guanxim_96x96_01_salto_na_tela_spritesheet.png) | 10 | 1 |
| [Preso na tela em loop](sprites/itens/guanxim/96x96/guanxim_96x96_02_preso_na_tela_loop_spritesheet.png) | 20 | 2 e 3 |
| [Escorrega e cai](sprites/itens/guanxim/96x96/guanxim_96x96_03_escorrega_e_cai_spritesheet.png) | 20 | 4 e 5 |

## Convenções

- Use letras minúsculas sem acentos e separe palavras com `_`.
- Use três dígitos para variantes de cenário e preserve o índice original, como em `placa_curva_esquerda_000.png`.
- Numere as folhas de animação com dois dígitos a partir de `01`.
- Inclua o nome do item na folha, como em `nitro_04_fogo_ignicao_spritesheet.png`.

## Atualização dos caminhos

Projetos que usam os caminhos anteriores precisam atualizar suas referências. Os elementos de pista ficam em `sprites/cenario/`, os carros em `sprites/karts/`, as telas em `sprites/interface/` e as caixas e slots em `sprites/itens/`.
