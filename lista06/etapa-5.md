# Etapa 5 — Repetição e listas

## Checkpoint

### 1. Qual valor o segundo bloco imprime?

A média das quatro notas é:

```text
(8 + 6.5 + 9 + 4) / 4
= 27.5 / 4
= 6.875
```

O código imprime `6.875`.

### 2. Índices da lista

- Índice do primeiro elemento: `0`.
- Índice do último elemento em função de `length`: `notas.length - 1`.
- Neste caso, como `length` é `4`, o último índice é `3`.

### 3. Laço que imprime os pares de 2 a 10

```javascript
for (let i = 2; i <= 10; i += 2) {
    console.log(i);
}
```

Saída:

```text
2
4
6
8
10
```

### 4. Teste de mesa do `total`

```javascript
let total = 0;

for (let i = 1; i <= 4; i++) {
    total += i;
}

console.log(total);
```

Teste de mesa:

| Volta | `i` | `total` |
|---:|---:|---:|
| 1 | 1 | 1 |
| 2 | 2 | 3 |
| 3 | 3 | 6 |
| 4 | 4 | 10 |

Saída: `10`.
