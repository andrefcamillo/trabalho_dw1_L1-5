# Lista 04 — Parte 02

Respostas das questões 13–29 do [estudo dirigido](../exercicios.pdf).

## 4. Tamanho de partida e atalho `flex`

13. `flex-basis` define o tamanho inicial do item no eixo principal, antes da distribuição de espaço livre. Com `width: 200px` e `flex-basis: 10rem`, a base é `10rem` (normalmente `160px` quando a fonte raiz mede `16px`); `flex-basis` prevalece sobre `width` nesse cálculo.

14. Com base zero, os itens começam sem consumir espaço principal. Assim, antes de considerar limites e outros fatores, a sobra corresponde à faixa inteira e `flex-grow` a reparte entre eles.

15. Valores equivalentes usuais:

   | Atalho | `flex-grow` | `flex-shrink` | `flex-basis` |
   |---|---:|---:|---|
   | `flex: initial` | `0` | `1` | `auto` |
   | `flex: 1` | `1` | `1` | `0%` |
   | `flex: auto` | `1` | `1` | `auto` |
   | `flex: none` | `0` | `0` | `auto` |

   Em muitos materiais, `flex: 1` é descrito de forma simplificada como `1 1 0`; os navegadores normalmente o expandem como `1 1 0%`.

16. **Com `flex: 1`:** os dois itens começam com base zero; os `600px` são divididos igualmente, resultando em **300px e 300px**.

   **Com `flex: auto`:** as bases são `100px` e `300px`; sobram `600px − 400px = 200px`. Como os fatores de crescimento são iguais, cada item recebe `100px`: as larguras finais são **200px e 400px**. Os resultados diferem porque `flex: 1` usa base zero, enquanto `flex: auto` parte do tamanho do conteúdo (ou do tamanho definido).

17. **Falso como afirmação universal.** `flex: 1` usa base zero e `flex: auto` usa base automática, que pode depender do conteúdo ou de `width`. Por isso, conteúdos iguais, por si só, não garantem bases iguais (por exemplo, se houver larguras definidas diferentes). Em uma situação simples em que as bases e demais restrições também são iguais, os resultados podem coincidir.

## 5. O mínimo que trava o encolhimento

18. O valor padrão `min-width: auto` pode impedir que o item encolha abaixo do tamanho mínimo do conteúdo, como uma palavra sem pontos de quebra. Em um item de linha, `min-width: 0` permite que a caixa encolha; para a palavra também caber, pode-se permitir a quebra com `overflow-wrap: anywhere`.

19. Isso pode aparecer no miolo de uma página com menu lateral e texto quando a área principal contém uma palavra ou URL muito longa, uma tabela larga ou código sem quebras. O item de texto pode ficar mais largo que o espaço restante e empurrar ou transbordar a página.

## 6. `order` e `align-self`

20.  
   a. **Na tela:** C, A, B, pois C tem `order: -1` e A e B têm o valor padrão `0`.  
   b. **Na navegação por Tab:** A, B, C; a ordem de foco continua seguindo a ordem do documento.  
   c. Leitores de tela normalmente seguem a ordem do documento, não a ordem visual criada por `order`. A diferença pode confundir pessoas que usam leitor de tela e também quem navega por teclado; `order` não deve ser usado para corrigir uma ordem semântica inadequada.

21. O valor padrão de `order` é **0**. Com `order: -1` e `order: 2`, aparece primeiro o item com `order: -1`.

22. `align-self: flex-end` substitui o `stretch` herdado e posiciona aquele filho no fim do eixo transversal, sem esticá-lo nesse eixo. `align-self: auto` usa o valor de `align-items` do pai; nesse caso, aplica `stretch` se o tamanho transversal do filho estiver automático e houver espaço para esticá-lo.

23. Use `align-items` no contêiner para alinhar todos os seus itens no eixo transversal. Use `align-self` em um item específico quando ele precisar de um alinhamento diferente do restante.

## 7. A página com miolo

24. Os itens diretos de `.pagina` são `header`, `.miolo` e `footer`. Os itens diretos de `.miolo` são `aside` e `main`.

25. `.miolo` é um item flexível de `.pagina`, mas também precisa ser um contêiner flexível para que seus próprios filhos diretos (`aside` e `main`) sejam itens flexíveis e possam ficar lado a lado.

26.  
   - `.pagina { display: flex; }`: torna os filhos diretos itens flexíveis.  
   - `flex-direction: column`: organiza esses itens no eixo vertical.  
   - `min-height: 100vh`: faz a página ter pelo menos a altura da janela.  
   - `.miolo { display: flex; }`: transforma o miolo em contêiner flexível; a direção padrão `row` coloca menu e texto lado a lado.  
   - `.miolo { flex: 1; }`: permite que o miolo cresça para ocupar o espaço vertical disponível entre topo e rodapé.  
   - `aside { flex: 0 0 10rem; }`: não cresce nem encolhe e parte de uma base de `10rem`.  
   - `main { flex: 1; }`: permite que o texto cresça e ocupe o espaço horizontal restante.  
   - `min-width: 0` em `main`: permite que a caixa encolha abaixo do mínimo automático do conteúdo, evitando que conteúdo largo force o miolo a transbordar.

## 8. Erros comuns e síntese

27. O erro é aplicar `flex-grow` ao contêiner: essa propriedade distribui crescimento entre **itens flexíveis**, não faz o próprio contêiner crescer. A correção é colocar `display: flex` no pai e `flex-grow: 1` no filho que deve receber a sobra.

28. Duas soluções comuns:
   - `min-width: 0` no item flexível de conteúdo permite que sua caixa encolha abaixo do mínimo automático. Para texto longo, combine com `overflow-wrap: anywhere`; é adequado quando o conteúdo deve caber na coluna.
   - `overflow-x: auto` no bloco que contém uma tabela ou trecho de código preserva sua largura e cria rolagem horizontal quando necessário; é adequado quando não se deve quebrar o conteúdo.

29.  
   - `flex-basis`: define o tamanho de partida do item no eixo principal.  
   - `flex-grow`: define quanto da sobra o item recebe em relação aos demais.  
   - `flex-shrink`: define como o item participa da redução quando falta espaço.  
   - `order`: altera a ordem visual dos itens flexíveis sem alterar a ordem do documento.  
   - `align-self`: define o alinhamento de um item no eixo transversal, sobrescrevendo o alinhamento geral do contêiner.
