# Banco de sprites

Use a pasta [sprites](sprites/) para importar os recursos do jogo.

| Categoria | Conteúdo |
| --- | --- |
| [Cenário](sprites/cenario/) | Arquibancada, árvores, grama, placas e proteções |
| [Karts](sprites/karts/) | Seis estados de movimento e direção |
| [Interface](sprites/interface/) | Fundo do menu inicial, menu de escolha e slider |
| [Itens comuns](sprites/itens/comuns/) | Caixa de itens e slot vazio |
| [Chupeta com mel](sprites/itens/chupeta_com_mel/) | Item, abertura da caixa e slot |
| [Guanxim](sprites/itens/guanxim/) | Sete animações e 84 quadros individuais |
| [Nitro](sprites/itens/nitro/) | Seis animações e 50 quadros individuais |

A pasta [arquivo/itens](arquivo/itens/) preserva as cinco cópias da antiga pasta `sprites/items`. Para evitar importações duplicadas, use os arquivos de `sprites/itens`.

## Como usar as animações

Guanxim e Nitro têm uma imagem completa na raiz de cada item. As subpastas numeradas seguem a ordem original das animações. Cada uma contém uma folha horizontal com o sufixo `_spritesheet.png` e uma pasta `frames/` com os mesmos quadros de 32 × 32 px, da esquerda para a direita.

Por exemplo, [a ignição do nitro](sprites/itens/nitro/04_fogo_ignicao/) tem dez quadros. Para repetir o fogo depois da ignição, use [fogo em loop](sprites/itens/nitro/05_fogo_loop/).

## Convenções

- Use letras minúsculas sem acentos e separe palavras com `_`.
- Use três dígitos para variantes de cenário e preserve o índice original, como em `placa_000.png`.
- Numere animações e quadros com dois dígitos a partir de `01`.
- Inclua o nome do item nos quadros, como em `nitro_fogo_ignicao_01.png`.

## Atualização dos caminhos

Projetos que usam os caminhos anteriores precisam atualizar suas referências. Os elementos de pista ficam em `sprites/cenario/`, os carros em `sprites/karts/`, as telas em `sprites/interface/` e as caixas e slots em `sprites/itens/`.
