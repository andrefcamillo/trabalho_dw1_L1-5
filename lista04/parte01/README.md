# Lista 04 — Parte 01

Respostas das questões 1–12 do [estudo dirigido](../exercicios.pdf). Os cálculos consideram uma faixa sem margens, bordas, preenchimentos ou `gap`, salvo indicação contrária.

## 1. Revisão da parte 1

1. **Contêiner** é o elemento que recebe `display: flex`; seus filhos diretos passam a ser os **itens flexíveis**. Portanto, `display: flex` é escrito no contêiner.

2. Sem `flex-direction`, vale `row`: o eixo principal é horizontal e, em uma página escrita da esquerda para a direita, corre da esquerda para a direita.

## 2. Crescer: `flex-grow`

3. A sobra de espaço é a diferença positiva entre o espaço disponível na faixa e o espaço ocupado pelos tamanhos de partida dos itens. Se todos têm `flex-grow: 0`, nenhum item a absorve: a sobra permanece livre.

4. O valor padrão de `flex-grow` é **0**, o que significa que o item **não cresce para ocupar a sobra**.

5. Na analogia da pizza, a **mesa** é a faixa/contêiner; cada **prato** é um item; a **sobra** é o espaço livre depois de acomodar os tamanhos de partida; e o **peso de `flex-grow`** determina quantas partes dessa sobra cada item recebe.

6. Use `flex-grow: 1` na marca, por exemplo `.marca { flex-grow: 1; }`. A marca cresce e ocupa a sobra; os links, sem crescimento, mantêm o tamanho necessário ao texto.

7. Soma dos pesos: `2 + 3 + 1 = 6`. Cada parte mede `600px ÷ 6 = 100px`. Assim:
   - item 1: `2 × 100px = 200px`;
   - item 2: `3 × 100px = 300px`;
   - item 3: `1 × 100px = 100px`.

8. Os tamanhos de partida somam `3 × 100px = 300px`, então sobram `600px − 300px = 300px`. Os pesos somam `0 + 1 + 2 = 3`, ou `100px` por parte. Larguras finais: **100px, 200px e 300px**, respectivamente.

## 3. Encolher: `flex-shrink`

9. `flex-shrink` entra em ação quando falta espaço para acomodar os itens. Seu valor padrão é **1**.

10. A soma inicial é `400px + 400px = 800px`; faltam `800px − 600px = 200px`. Como os itens têm a mesma base e o mesmo fator de encolhimento, cada um perde `100px` e fica com **300px**.

11. O primeiro item não encolhe e permanece com **400px**. O segundo absorve os `200px` que faltam e fica com **200px**. O conjunto mede `400px + 200px = 600px`, portanto cabe exatamente na faixa.

12. Um ícone de tamanho fixo em uma barra de navegação pode usar `flex-shrink: 0`: assim ele não fica comprimido ou distorcido quando o texto ao redor precisa de espaço.
