# Banco de sprites

Use a pasta [sprites](sprites/) para importar os recursos do jogo.

| Categoria | Conteúdo |
| --- | --- |
| [Cenário](sprites/cenario/) | Arquibancada, árvores, grama, placas e proteções |
| [Karts](sprites/karts/) | Seis estados de movimento e direção |
| [Interface](sprites/interface/) | Fundo do menu inicial, menu de escolha e slider |
| [Itens comuns](sprites/itens/comuns/) | Caixa de itens e slot vazio |
| [Chupeta com mel](sprites/itens/chupeta_com_mel/) | Item, abertura da caixa e slot |
| [Guanxim](sprites/itens/guanxim/) | Sete folhas de animação |
| [Nitro](sprites/itens/nitro/) | Seis folhas de animação |
| [Óleo](sprites/itens/oleo/) | Cinco folhas de animação |

A pasta [arquivo/itens](arquivo/itens/) preserva as cinco cópias da antiga pasta `sprites/items`. Para evitar importações duplicadas, use os arquivos de `sprites/itens`.

## Como usar as animações

Guanxim, Nitro e Óleo têm uma imagem completa na raiz de cada item. Ao lado dela, as folhas horizontais seguem a ordem original das animações. O número vem depois do nome do item. Leia os quadros de 32 × 32 px da esquerda para a direita.

Por exemplo, [a ignição do nitro](sprites/itens/nitro/nitro_04_fogo_ignicao_spritesheet.png) tem dez quadros. Para repetir o fogo depois da ignição, use [fogo em loop](sprites/itens/nitro/nitro_05_fogo_loop_spritesheet.png).

Para o Óleo, reproduza [o espalhamento](sprites/itens/oleo/oleo_04_espalhando_spritesheet.png) uma vez e repita [o ciclo da poça](sprites/itens/oleo/oleo_05_poca_loop_spritesheet.png) enquanto ela estiver na pista. Cada etapa tem 12 quadros.

## Convenções

- Use letras minúsculas sem acentos e separe palavras com `_`.
- Use três dígitos para variantes de cenário e preserve o índice original, como em `placa_curva_esquerda_000.png`.
- Numere as folhas de animação com dois dígitos a partir de `01`.
- Inclua o nome do item na folha, como em `nitro_04_fogo_ignicao_spritesheet.png`.

## Atualização dos caminhos

Projetos que usam os caminhos anteriores precisam atualizar suas referências. Os elementos de pista ficam em `sprites/cenario/`, os carros em `sprites/karts/`, as telas em `sprites/interface/` e as caixas e slots em `sprites/itens/`.
