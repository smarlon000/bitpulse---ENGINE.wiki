Para manter o mesmo padrão das suas wikis anteriores:

# Documentação do Endpoint Testado — Porta Lógica

## Endpoint

**POST /gate**

---

## Descrição

Endpoint responsável por simular o funcionamento de portas lógicas digitais. O usuário informa qual porta lógica deseja utilizar e os valores das entradas. O sistema processa a operação e retorna o resultado correspondente.

---

## Headers

**Content-Type:** application/json

---

## Body

> {
> "gate": "String",
> "a": INT,
> "b": INT
> }

---

## Respostas

### 200 OK — Sucesso (Porta OR com duas entradas desligadas)

**Requisição**

> {
> "gate": "OR",
> "a": 0,
> "b": 0
> }

**Resposta**

> {
> "status": "sucesso",
> "gate": "OR",
> "entradas": {
> "a": 0,
> "b": 0
> },
> "saida": 0,
> "timestamp": "2026-05-31T03:20:36.564Z"
> }

---

### 200 OK — Sucesso (Porta XOR com entradas diferentes)

**Requisição**

> {
> "gate": "XOR",
> "a": 1,
> "b": 0
> }

**Resposta**

> {
> "status": "sucesso",
> "gate": "XOR",
> "entradas": {
> "a": 1,
> "b": 0
> },
> "saida": 1,
> "timestamp": "2026-05-31T03:20:36.564Z"
> }

---

### 200 OK — Sucesso (Porta NOT invertendo valor 0)

**Requisição**

> {
> "gate": "NOT",
> "a": 0
> }

**Resposta**

> {
> "status": "sucesso",
> "gate": "NOT",
> "entradas": {
> "a": 0
> },
> "saida": 1,
> "timestamp": "2026-05-31T03:20:36.564Z"
> }

---

### 200 OK — Sucesso (Porta AND com uma entrada desligada)

**Requisição**

> {
> "gate": "AND",
> "a": 0,
> "b": 1
> }

**Resposta**

> {
> "status": "sucesso",
> "gate": "AND",
> "entradas": {
> "a": 0,
> "b": 1
> },
> "saida": 0,
> "timestamp": "2026-05-31T03:20:36.564Z"
> }

---

### 400 BAD REQUEST — Porta lógica não suportada

**Requisição**

> {
> "gate": "NOR",
> "a": 1,
> "b": 1
> }

**Resposta**

> {
> "status": "erro",
> "mensagem": "Porta lógica inválida",
> "codigoErro": "GATE_INVALIDA",
> "timestamp": "2026-05-31T03:20:36.564Z"
> }

---

### 400 BAD REQUEST — Entrada A com valor fora do permitido

**Requisição**

> {
> "gate": "AND",
> "a": 3,
> "b": 1
> }

**Resposta**

> {
> "status": "erro",
> "mensagem": "Entrada A inválida. Use 0 ou 1.",
> "codigoErro": "ENTRADA_A_INVALIDA",
> "timestamp": "2026-05-31T03:20:36.564Z"
> }

---

### 400 BAD REQUEST — Entrada B com valor fora do permitido

**Requisição**

> {
> "gate": "OR",
> "a": 1,
> "b": -1
> }

**Resposta**

> {
> "status": "erro",
> "mensagem": "Entrada B inválida. Use 0 ou 1.",
> "codigoErro": "ENTRADA_B_INVALIDA",
> "timestamp": "2026-05-31T03:20:36.564Z"
> }

---

### 400 BAD REQUEST — Entrada A enviada como texto

**Requisição**

> {
> "gate": "XOR",
> "a": "um",
> "b": 1
> }

**Resposta**

> {
> "status": "erro",
> "mensagem": "Entrada A inválida. Use 0 ou 1.",
> "codigoErro": "ENTRADA_A_INVALIDA",
> "timestamp": "2026-05-31T03:20:36.564Z"
> }

---

### 400 BAD REQUEST — Entrada B enviada como texto

**Requisição**

> {
> "gate": "AND",
> "a": 1,
> "b": "zero"
> }

**Resposta**

> {
> "status": "erro",
> "mensagem": "Entrada B inválida. Use 0 ou 1.",
> "codigoErro": "ENTRADA_B_INVALIDA",
> "timestamp": "2026-05-31T03:20:36.564Z"
> }

---

### 400 BAD REQUEST — Campo gate vazio

**Requisição**

> {
> "gate": "",
> "a": 1,
> "b": 1
> }

**Resposta**

> {
> "status": "erro",
> "mensagem": "Porta lógica inválida",
> "codigoErro": "GATE_INVALIDA",
> "timestamp": "2026-05-31T03:20:36.564Z"
> }
