# Deserto do Pixel Bros Racing

![Exemplo de montagem](previa.png)

Use filtro Nearest na Godot. Escolha os atlas ou os PNGs individuais. Os originais editáveis ficam em fontes.

## Camadas

1. Preencha o chão com areia_16.png em uma grade de 16 × 16 px. Misture areia lisa e fina e use ondas e pedrinhas com menor frequência.
2. Em outra TileMapLayer, use terra_32.png com regiões de 32 × 32 px. As peças incluem a areia das margens. Para karts de 32 px, experimente escala 3× nessa camada para uma via de 72 px de largura útil. A prévia ilustra as conexões em escala nativa.
3. Use objetos_32.png com regiões de 32 × 32 px. Para o paredão e a duna, use os PNGs de 64 × 64 px separadamente. As sombras fazem parte dos objetos. Configure colisões apenas onde houver obstáculos.

## Pista de terra

O número em terra_NN indica as saídas. Some 1 para cima, 2 para a direita, 4 para baixo e 8 para a esquerda. A folha segue a ordem de 00 a 15, da esquerda para a direita, de cima para baixo.

| Peças | Uso |
| --- | --- |
| 00 | Mancha isolada |
| 01, 02, 04, 08 | Pontas |
| 05, 10 | Reta vertical e horizontal |
| 03, 06, 09, 12 | Curvas |
| 07, 11, 13, 14 | Entroncamentos |
| 15 | Cruzamento |

Para reproduzir as duas curvas da prévia, use 10, 12, 05, 03 e 10 nessa ordem, seguindo as saídas.
