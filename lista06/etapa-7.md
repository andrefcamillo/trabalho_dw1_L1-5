# Etapa 7 — DOM e eventos

## Alterações solicitadas

Após alterar o texto da mensagem e definir a cor verde:

```javascript
const mensagem = document.getElementById("mensagem");
const botao = document.querySelector("#botao");
const contador = document.getElementById("contador");

mensagem.textContent = "O JavaScript está funcionando!";
mensagem.style.color = "green";

let cliques = 0;

botao.addEventListener("click", () => {
    cliques++;
    contador.textContent = cliques;
    botao.textContent = "Clicado!";
});
```

## Checkpoint

### 1. O que acontece ao remover o `defer`

Sem `defer`, o JavaScript pode executar antes de os elementos do HTML existirem na árvore DOM.

Pode aparecer um erro parecido com:

```text
TypeError: Cannot set properties of null
```

Isso acontece porque `getElementById` ou `querySelector` pode retornar `null`, ou seja, nenhum elemento correspondente foi encontrado no momento da busca.

Depois de recolocar `defer`, o navegador executa o script após a leitura do HTML.

### 2. Passo a passo de cada clique

1. O usuário clica no botão.
2. O navegador identifica o evento `"click"`.
3. O `addEventListener` executa a função associada ao botão.
4. A função soma `1` à variável `cliques`.
5. O novo valor é colocado no elemento `<span id="contador">`.
6. O texto do botão passa a ser `"Clicado!"`.

### 3. Por que `cliques` usa `let`

`cliques` precisa aumentar a cada clique:

```javascript
cliques++;
```

Como seu valor é reatribuído, a variável deve ser criada com `let`.

Uma variável criada com `const` não pode receber uma nova atribuição.
