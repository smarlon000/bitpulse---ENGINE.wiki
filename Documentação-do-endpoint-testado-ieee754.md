# Documentação do Endpoint Testado — IEEE 754

## Endpoint

**POST /ieee754**

---

## Descrição

Endpoint responsável por receber um valor decimal e convertê-lo para o padrão IEEE 754 de 32 bits. O sistema retorna a representação completa do número, incluindo sinal, expoente, mantissa e o valor binário correspondente.

---

## Headers

**Content-Type:** application/json

---

## Body

> {
> "valor": decimal
> }

---

## Respostas

### 200 OK — Sucesso (Conversão do número 1.5)

**Requisição**

> {
> "valor": 1.5
> }

**Resposta**

> {
> "status": "sucesso",
> "valor": 1.5,
> "ieee754": {
> "sinal": "0",
> "expoente": "01111111",
> "mantissa": "10000000000000000000000",
> "binario32": "00111111110000000000000000000000"
> },
> "timestamp": "2026-05-31T16:42:17.216Z"
> }

---

### 200 OK — Sucesso (Conversão do número -2.75)

**Requisição**

> {
> "valor": -2.75
> }

**Resposta**

> {
> "status": "sucesso",
> "valor": -2.75,
> "ieee754": {
> "sinal": "1",
> "expoente": "10000000",
> "mantissa": "01100000000000000000000",
> "binario32": "11000000001100000000000000000000"
> },
> "timestamp": "2026-05-31T16:43:23.853Z"
> }

---

### 200 OK — Sucesso (Conversão do número inteiro 10)

**Requisição**

> {
> "valor": 10
> }

**Resposta**

> {
> "status": "sucesso",
> "valor": 10,
> "ieee754": {
> "sinal": "0",
> "expoente": "10000010",
> "mantissa": "01000000000000000000000",
> "binario32": "01000001001000000000000000000000"
> },
> "timestamp": "2026-05-31T16:44:10.512Z"
> }

---

### 200 OK — Sucesso (Conversão do número zero)

**Requisição**

> {
> "valor": 0
> }

**Resposta**

> {
> "status": "sucesso",
> "valor": 0,
> "ieee754": {
> "sinal": "0",
> "expoente": "00000000",
> "mantissa": "00000000000000000000000",
> "binario32": "00000000000000000000000000000000"
> },
> "timestamp": "2026-05-31T16:45:01.123Z"
> }

---

### 400 BAD REQUEST — Campo valor não informado

**Requisição**

> {
> }

**Resposta**

> {
> "status": "erro",
> "mensagem": "Campo valor é obrigatório",
> "codigoErro": "VALOR_AUSENTE",
> "timestamp": "2026-05-31T16:46:15.847Z"
> }

---

### 400 BAD REQUEST — Campo valor nulo

**Requisição**

> {
> "valor": null
> }

**Resposta**

> {
> "status": "erro",
> "mensagem": "Campo valor é obrigatório",
> "codigoErro": "VALOR_AUSENTE",
> "timestamp": "2026-05-31T16:46:55.302Z"
> }

---

### 400 BAD REQUEST — Valor enviado como texto

**Requisição**

> {
> "valor": "abc"
> }

**Resposta**

> {
> "status": "erro",
> "mensagem": "Valor inválido. Informe um número decimal.",
> "codigoErro": "VALOR_INVALIDO",
> "timestamp": "2026-05-31T16:48:44.272Z"
> }

---

### 400 BAD REQUEST — Valor enviado como string numérica

**Requisição**

> {
> "valor": "25.8"
> }

**Resposta**

> {
> "status": "erro",
> "mensagem": "Valor inválido. Informe um número decimal.",
> "codigoErro": "VALOR_INVALIDO",
> "timestamp": "2026-05-31T16:49:31.518Z"
> }

---

### 400 BAD REQUEST — Valor vazio

**Requisição**

> {
> "valor": ""
> }

**Resposta**

> {
> "status": "erro",
> "mensagem": "Campo valor é obrigatório",
> "codigoErro": "VALOR_AUSENTE",
> "timestamp": "2026-05-31T16:50:12.704Z"
> }
