# Teste de API com Partições de Equivalência ‐ Conversor IEEE 754

## Endpoint

**POST /ieee754**

---

## Partições de Equivalência

### P1 — Valor decimal positivo válido

**Descrição:** Número decimal positivo informado corretamente.

**Resultado esperado:** 200 OK com representação IEEE 754 válida e sinal igual a "0".

---

### P2 — Valor decimal negativo válido

**Descrição:** Número decimal negativo informado corretamente.

**Resultado esperado:** 200 OK com representação IEEE 754 válida e sinal igual a "1".

---

### P3 — Valor ausente

**Descrição:** Campo valor não informado, nulo ou vazio na requisição.

**Resultado esperado:** 400 BAD REQUEST com mensagem indicando que o campo valor é obrigatório.

---

### P4 — Valor não numérico

**Descrição:** Campo valor preenchido com texto ou tipo inválido.

**Resultado esperado:** 400 BAD REQUEST com mensagem informando que o valor é inválido.

---

## Casos de Teste

### CT01 — Decimal positivo válido

**Partição:** P1

**Requisição:**

> {
> "valor": 1.5
> }

**Resultado esperado:** Conversão realizada com sucesso e campo `"sinal": "0"`.

---

### CT02 — Decimal negativo válido

**Partição:** P2

**Requisição:**

> {
> "valor": -2.75
> }

**Resultado esperado:** Conversão realizada com sucesso e campo `"sinal": "1"`.

---

### CT03 — Valor ausente

**Partição:** P3

**Requisição:**

> {
> }

**Resultado esperado:** Conversão inválida. O sistema deve retornar erro informando que o campo valor é obrigatório.

---

### CT04 — Valor vazio

**Partição:** P3

**Requisição:**

> {
> "valor": ""
> }

**Resultado esperado:** Conversão inválida. O sistema deve retornar erro informando que o campo valor é obrigatório.

---

### CT05 — Valor não numérico

**Partição:** P4

**Requisição:**

> {
> "valor": "abc"
> }

**Resultado esperado:** Conversão inválida. O sistema deve retornar erro informando que é necessário fornecer um valor numérico válido.

---

### CT06 — Valor numérico enviado como texto

**Partição:** P4

**Requisição:**

> {
> "valor": "25.8"
> }

**Resultado esperado:** Conversão inválida. O sistema deve retornar erro informando que o valor enviado não está no formato numérico esperado.
