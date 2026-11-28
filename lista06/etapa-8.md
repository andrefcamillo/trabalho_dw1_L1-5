# Etapa 8 — Mini-projeto: calculadora de média

## 8.1 — HTML

```html
<body>
    <h2>Calculadora de média</h2>

    <label>
        Nota 1:
        <input type="number" id="nota1" min="0" max="10" step="0.1">
    </label>
    <br>

    <label>
        Nota 2:
        <input type="number" id="nota2" min="0" max="10" step="0.1">
    </label>
    <br>

    <button id="calcular">Calcular</button>
    <p id="resultado"></p>
</body>
```

## 8.2 — Estrutura do JavaScript

```javascript
const NOTA_MINIMA = 6;

function calcularMedia(n1, n2) {
    // TODO 1
}

function notaValida(n) {
    // TODO 2
}

const botaoCalcular = document.getElementById("calcular");
const resultado = document.getElementById("resultado");

botaoCalcular.addEventListener("click", () => {
    const texto1 = document.getElementById("nota1").value;
    const texto2 = document.getElementById("nota2").value;
    const n1 = Number(texto1);
    const n2 = Number(texto2);

    console.log("Digitado:", texto1, texto2, typeof texto1);

    // TODO 3
    // TODO 4
});
```

## 8.3 — Cálculo da média

```javascript
function calcularMedia(n1, n2) {
    return (n1 + n2) / 2;
}
```

Testes esperados:

- `calcularMedia(8, 7)` retorna `7.5`.
- `calcularMedia(10, 5)` retorna `7.5`.
- `calcularMedia(6, 6)` retorna `6`.

Não use `n1 + n2 / 2`, pois a divisão será feita antes da soma. Por exemplo, para `n1 = 8` e `n2 = 6`, a expressão produz `8 + 3 = 11`, enquanto a média correta é `(8 + 6) / 2 = 7`.

## 8.4 — Validação da nota

```javascript
function notaValida(n) {
    return !Number.isNaN(n) && n >= 0 && n <= 10;
}
```

Testes:

| Entrada | Resultado |
|---|---|
| `notaValida(5)` | `true` |
| `notaValida(10)` | `true` |
| `notaValida(11)` | `false` |
| `notaValida(-1)` | `false` |
| `notaValida(NaN)` | `false` |

## 8.5 — Validação, cálculo e resultado

```javascript
botaoCalcular.addEventListener("click", () => {
    const texto1 = document.getElementById("nota1").value;
    const texto2 = document.getElementById("nota2").value;
    const n1 = Number(texto1);
    const n2 = Number(texto2);

    if (
        texto1 === "" ||
        texto2 === "" ||
        !notaValida(n1) ||
        !notaValida(n2)
    ) {
        resultado.textContent = "Informe duas notas entre 0 e 10.";
        return;
    }

    const media = calcularMedia(n1, n2);
    let situacao;

    if (media >= NOTA_MINIMA) {
        situacao = "Aprovado";
    } else {
        situacao = "Abaixo da média";
    }

    resultado.textContent = `Média: ${media.toFixed(1)} - ${situacao}`;
});
```

O campo vazio precisa ser testado pelo texto antes da conversão com `Number`, pois `Number("")` resulta em `0`.

## Código JavaScript completo

```javascript
const NOTA_MINIMA = 6;

function calcularMedia(n1, n2) {
    return (n1 + n2) / 2;
}

function notaValida(n) {
    return !Number.isNaN(n) && n >= 0 && n <= 10;
}

const botaoCalcular = document.getElementById("calcular");
const resultado = document.getElementById("resultado");

botaoCalcular.addEventListener("click", () => {
    const texto1 = document.getElementById("nota1").value;
    const texto2 = document.getElementById("nota2").value;
    const n1 = Number(texto1);
    const n2 = Number(texto2);

    if (
        texto1 === "" ||
        texto2 === "" ||
        !notaValida(n1) ||
        !notaValida(n2)
    ) {
        resultado.textContent = "Informe duas notas entre 0 e 10.";
        return;
    }

    const media = calcularMedia(n1, n2);
    let situacao;

    if (media >= NOTA_MINIMA) {
        situacao = "Aprovado";
    } else {
        situacao = "Abaixo da média";
    }

    resultado.textContent = `Média: ${media.toFixed(1)} - ${situacao}`;
});
```

## 8.6 — Resultados do teste

| Nota 1 | Nota 2 | Resultado esperado | Deu certo? |
|---:|---:|---|---|
| 8 | 7 | `Média: 7.5 - Aprovado` | |
| 5 | 6 | `Média: 5.5 - Abaixo da média` | |
| 6 | 6 | `Média: 6.0 - Aprovado` | |
| 10 | 10 | `Média: 10.0 - Aprovado` | |
| vazio | 5 | `Informe duas notas entre 0 e 10.` | |
| 11 | 5 | `Informe duas notas entre 0 e 10.` | |

## Checkpoint

### 1. Por que usar uma função separada?

O cálculo da média fica organizado, reutilizável e fácil de testar separadamente. O `addEventListener` fica responsável principalmente pela leitura dos campos e pela interface.

### 2. Mudança da média mínima

Seria necessário alterar apenas uma linha:

```javascript
const NOTA_MINIMA = 7;
```

O resto do código usa a constante `NOTA_MINIMA`, portanto a comparação será atualizada automaticamente.
