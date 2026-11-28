# Etapa 6 — Funções

## Checkpoint

### 1. Erro da função soma

Código fornecido:

```javascript
function soma(a, b) {
    a + b;
}

console.log(soma(2, 3));
```

A função não devolve o resultado porque não possui `return`. Por isso, `console.log(soma(2, 3))` imprime `undefined`.

Correção:

```javascript
function soma(a, b) {
    return a + b;
}

console.log(soma(2, 3));
```

Saída: `5`.

### 2. Função `ehPar`

```javascript
function ehPar(n) {
    return n % 2 === 0;
}

console.log(ehPar(4));
console.log(ehPar(5));
```

Saída:

```text
true
false
```

### 3. Diferença entre `console.log(x)` e `return x`

- `console.log(x)` apenas mostra o valor no console.
- `return x` devolve o valor para quem chamou a função.
- O valor devolvido por `return` pode ser guardado em uma variável ou usado em outra expressão.

Exemplo:

```javascript
function dobro(x) {
    return x * 2;
}

const resultado = dobro(5) + 10;
console.log(resultado); // 20
```
