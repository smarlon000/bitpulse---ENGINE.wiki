# Relatório de Execução de Teste ‐ API de Porta Lógica Digital

## Endpoint testado

**POST /gate**

---

## Ambiente de testes

**Ferramenta:** Postman  
**Ambiente:** Local (localhost)  
**Base URL:** http://localhost:3000/  
**Data de execução:** 31/05/2026

---

## Casos de Teste e Evidências

### CT01 - Porta OR válida e entradas válidas

**Resultado esperado:** 200 OK — Sucesso  
**Resultado obtido:** 200 OK — Sucesso  
**Status:** Aprovado

**Evidência (Response Body - Postman):**

> {
> "status": "sucesso",
> "gate": "OR",
> "entradas": {
> "a": 1,
> "b": 0
> },
> "saida": 1,
> "timestamp": "2026-05-31T15:57:18.760Z"
> }

---

### CT02 - Porta lógica inválida

**Resultado esperado:** 400 BAD REQUEST — Erro  
**Resultado obtido:** 400 BAD REQUEST — Erro  
**Status:** Aprovado

**Evidência (Response Body - Postman):**

> {
> "status": "erro",
> "mensagem": "Porta lógica inválida",
> "codigoErro": "GATE_INVALIDA",
> "timestamp": "2026-05-31T15:59:49.716Z"
> }

---

### CT03 - Entrada A inválida

**Resultado esperado:** 400 BAD REQUEST — Erro  
**Resultado obtido:** 400 BAD REQUEST — Erro  
**Status:** Aprovado

**Evidência (Response Body - Postman):**

> {
> "status": "erro",
> "mensagem": "Entrada A inválida. Use 0 ou 1.",
> "codigoErro": "ENTRADA_A_INVALIDA",
> "timestamp": "2026-05-31T16:01:14.519Z"
> }

---

### CT04 - Entrada B inválida

**Resultado esperado:** 400 BAD REQUEST — Erro  
**Resultado obtido:** 400 BAD REQUEST — Erro  
**Status:** Aprovado

**Evidência (Response Body - Postman):**

> {
> "status": "erro",
> "mensagem": "Entrada B inválida. Use 0 ou 1.",
> "codigoErro": "ENTRADA_B_INVALIDA",
> "timestamp": "2026-05-31T16:02:47.630Z"
> }

---

### CT05 - Porta NOT válida

**Resultado esperado:** 200 OK — Sucesso  
**Resultado obtido:** 200 OK — Sucesso  
**Status:** Aprovado

**Evidência (Response Body - Postman):**

> {
> "status": "sucesso",
> "gate": "NOT",
> "entradas": {
> "a": 0
> },
> "saida": 1,
> "timestamp": "2026-05-31T16:04:10.482Z"
> }

---

### CT06 - Porta XOR válida

**Resultado esperado:** 200 OK — Sucesso  
**Resultado obtido:** 200 OK — Sucesso  
**Status:** Aprovado

**Evidência (Response Body - Postman):**

> {
> "status": "sucesso",
> "gate": "XOR",
> "entradas": {
> "a": 1,
> "b": 0
> },
> "saida": 1,
> "timestamp": "2026-05-31T16:05:53.127Z"
> }

---

## Resultados

| Caso de Teste | Resultado |
|---------------|-----------|
| CT01 | Aprovado |
| CT02 | Aprovado |
| CT03 | Aprovado |
| CT04 | Aprovado |
| CT05 | Aprovado |
| CT06 | Aprovado |

**Total de testes:** 6  
**Aprovados:** 6  
**Reprovados:** 0

