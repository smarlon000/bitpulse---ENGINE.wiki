# Modelagem de Teste de Interface — Particionamento de Equivalência

**Tela:** Conversor IEEE 754
**URL:** [http://localhost:3000](http://localhost:3000)

---

## Partições de Equivalência

| Índice | Partição        | Descrição                        | Resultado Esperado                  |
| ------ | --------------- | -------------------------------- | ----------------------------------- |
| P1     | Número positivo | Valor decimal positivo informado | Sinal "0" na representação IEEE 754 |
| P2     | Número negativo | Valor decimal negativo informado | Sinal "1" na representação IEEE 754 |
| P3     | Valor zero      | Número zero informado            | Binário com 32 zeros                |

---

## Casos de Teste

### CT01 — Partição P1: Número positivo

**Valor:** 1.5

**Resultado esperado:**

> {
> "sinal": "0"
> }

---

### CT02 — Partição P2: Número negativo

**Valor:** -2.75

**Resultado esperado:**

> {
> "sinal": "1"
> }

---

### CT03 — Partição P3: Valor zero

**Valor:** 0

**Resultado esperado:**

> {
> "binario32": "00000000000000000000000000000000"
> }

---

### CT04 — Partição P1: Número positivo inteiro

**Valor:** 10

**Resultado esperado:**

> {
> "sinal": "0"
> }

---

### CT05 — Partição P2: Número negativo inteiro

**Valor:** -8

**Resultado esperado:**

> {
> "sinal": "1"
> }

---

### CT06 — Partição P1: Número decimal positivo

**Valor:** 25.8

**Resultado esperado:**

> {
> "sinal": "0"
> }

Conversão IEEE 754 realizada com sucesso.

---


