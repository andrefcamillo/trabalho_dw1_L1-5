# Lista 02 — Flexbox

Respostas das questões de múltipla escolha e dissertativas.

## Parte A — Múltipla escolha

1. **Alternativa (c) — `display: flex`.** Esse valor transforma o elemento em um contêiner flexível, permitindo organizar seus elementos filhos usando o modelo Flexbox.

2. **Alternativa (b) — da esquerda para a direita, por padrão.** Com `flex-direction: row`, o eixo principal começa à esquerda e segue para a direita em uma página escrita nesse sentido.

3. **Alternativa (c) — `row`.** Esse é o valor padrão de `flex-direction` e organiza os itens horizontalmente.

4. **Alternativa (b) — `wrap`.** `flex-wrap: wrap` permite que os itens passem para uma nova linha quando não houver espaço suficiente no contêiner.

5. **Alternativa (a) — `flex-direction` + `flex-wrap`.** `flex-flow` é o atalho que permite definir essas duas propriedades ao mesmo tempo.

6. **Alternativa (b) — no eixo principal.** `justify-content` controla a distribuição e o alinhamento dos itens ao longo do eixo principal do Flexbox.

7. **Alternativa (c) — `space-between`.** Essa opção posiciona o primeiro item no início, o último no final e distribui espaços iguais entre os itens.

8. **Alternativa (a) — `justify-content: center` e `align-items: center`.** A primeira declaração centraliza no eixo principal e a segunda no eixo cruzado; juntas, centralizam o item nos dois eixos.

9. **Alternativa (c) — `stretch`.** Esse é o valor padrão de `align-items`; os itens se estendem no eixo cruzado quando suas dimensões permitem.

10. **Alternativa (c) — `align-self`.** Essa propriedade altera o alinhamento de um único item no eixo cruzado sem modificar os demais.

## Parte B — Dissertativas e análise de código

11. **Diferença entre eixo principal e eixo cruzado**

O eixo principal é a direção em que os itens são organizados por `flex-direction`. O eixo cruzado é perpendicular ao eixo principal. Por exemplo, com `flex-direction: row`, o eixo principal é horizontal e o cruzado é vertical.

12. **Disposição dos itens A, B e C**

Os itens A, B e C ficam organizados horizontalmente porque foi usado `flex-direction: row`.

`justify-content: space-around` distribui espaços ao redor dos três itens: antes de A, entre A e B, entre B e C e depois de C.

`align-items: center` centraliza os itens verticalmente dentro do painel de 200px de altura. Cada item mede 80px de largura por 60px de altura; assim, ficam lado a lado e centralizados verticalmente.

13. **Diferença entre `row` e `column`**

`flex-direction: row` organiza os itens horizontalmente, formando uma linha. Nesse caso, `justify-content` atua horizontalmente e `align-items` verticalmente.

`flex-direction: column` organiza os itens verticalmente, formando uma coluna. Nesse caso, `justify-content` atua verticalmente e `align-items` horizontalmente.

14. **Diferença entre `align-items` e `align-content`**

`align-items` controla o alinhamento dos itens no eixo cruzado dentro de uma linha ou coluna.

`align-content` controla a distribuição das linhas ou colunas do contêiner flexível no eixo cruzado. Só tem efeito visível quando há duas ou mais linhas ou colunas — normalmente com `flex-wrap: wrap` — e existe espaço sobrando no contêiner.

15. **`flex-grow`, `flex-shrink` e `flex-basis`**

- `flex-grow` define quanto um item pode crescer para ocupar espaço disponível.
- `flex-shrink` define quanto um item pode diminuir quando não existe espaço suficiente.
- `flex-basis` define o tamanho inicial do item antes da distribuição de espaço.

No atalho `flex: 2 1 200px`:

- `2` é `flex-grow`: o item pode crescer proporcionalmente em duas partes;
- `1` é `flex-shrink`: o item pode diminuir proporcionalmente;
- `200px` é `flex-basis`: o tamanho inicial do item é 200px.

## Parte prática

Os exemplos de código da lista estão na pasta [parte_c](./parte_c/).
