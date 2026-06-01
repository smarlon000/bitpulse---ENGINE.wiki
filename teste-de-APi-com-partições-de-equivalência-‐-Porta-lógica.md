# Teste de API com Partições de Equivalência ‐ Porta Lógica

## Endpoint

**POST /gate**

---

## Partições de Equivalência

### P1 — Porta válida e entradas válidas

**Descrição:** Porta lógica pertencente ao conjunto AND, OR, NOT ou XOR, com entradas válidas (0 ou 1).

**Resultado esperado:** 200 OK com a saída calculada corretamente.

---

### P2 — Porta inválida

**Descrição:** Porta lógica não suportada pela aplicação.

**Resultado esperado:** 400 BAD REQUEST com mensagem informando que a porta lógica é inválida.

---

### P3 — Entrada A inválida

**Descrição:** Valor informado para a entrada A diferente de 0 ou 1.

**Resultado esperado:** 400 BAD REQUEST com mensagem informando que a entrada A é inválida.

---

### P4 — Entrada B inválida

**Descrição:** Valor informado para a entrada B diferente de 0 ou 1.

**Resultado esperado:** 400 BAD REQUEST com mensagem informando que a entrada B é inválida.

---

## Casos de Teste

### CT01 — Porta válida com saída igual a 1

**Partição:** P1

**Requisição:**

> {
> "gate": "OR",
> "a": 1,
> "b": 0
> }

**Resultado esperado:** Operação realizada com sucesso e retorno contendo `"saida": 1`.

---

### CT02 — Porta válida com saída igual a 0

**Partição:** P1

**Requisição:**

> {
> "gate": "XOR",
> "a": 1,
> "b": 1
> }

**Resultado esperado:** Operação realizada com sucesso e retorno contendo `"saida": 0`.

---

### CT03 — Porta inválida

**Partição:** P2

**Requisição:**

> {
> "gate": "NOR",
> "a": 1,
> "b": 0
> }

**Resultado esperado:** Erro 400 informando que a porta lógica é inválida.

---

### CT04 — Entrada A inválida

**Partição:** P3

**Requisição:**

> {
> "gate": "AND",
> "a": -1,
> "b": 1
> }

**Resultado esperado:** Erro 400 com a mensagem "Entrada A inválida. Use 0 ou 1."

---

### CT05 — Entrada B inválida

**Partição:** P4

**Requisição:**

> {
> "gate": "OR",
> "a": 1,
> "b": 3
> }

**Resultado esperado:** Erro 400 com a mensagem "Entrada B inválida. Use 0 ou 1."

---

### CT06 — Porta NOT válida

**Partição:** P1

**Requisição:**

> {
> "gate": "NOT",
> "a": 0
> }

**Resultado esperado:** Operação realizada com sucesso e retorno contendo `"saida": 1`.

---

### CT07 — Porta NOT com entrada inválida

**Partição:** P3

**Requisição:**

> {
> "gate": "NOT",
> "a": 8
> }

**Resultado esperado:** Erro 400 com a mensagem "Entrada A inválida. Use 0 ou 1.".

---
