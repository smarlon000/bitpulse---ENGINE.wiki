# Implementação de Teste no Postman — Porta Lógica

## Implementação no Postman

**POST** [http://localhost:3000/gate](http://localhost:3000/gate)

---

## Configuração padrão da requisição

**Headers:**

**Key:** Content-Type
**Value:** application/json

**Autenticação:** Não aplicável

---

## Caso de Teste 01 - Sucesso

**Body (Request):**

> {
> "gate": "OR",
> "a": 0,
> "b": 1
> }

**Testes (Postman - Tests):**

> pm.test("Status code deve ser 200", function () {
> pm.response.to.have.status(200);
> });
>
> pm.test("Saída deve ser 1", function () {
> var json = pm.response.json();
> pm.expect(json.saida).to.eql(1);
> });
>
> pm.test("Porta deve ser OR", function () {
> var json = pm.response.json();
> pm.expect(json.gate).to.eql("OR");
> });

---

## Caso de Teste 02 - Sucesso

**Body (Request):**

> {
> "gate": "NOT",
> "a": 0
> }

**Testes (Postman - Tests):**

> pm.test("Status code deve ser 200", function () {
> pm.response.to.have.status(200);
> });
>
> pm.test("Saída deve ser 1", function () {
> var json = pm.response.json();
> pm.expect(json.saida).to.eql(1);
> });
>
> pm.test("Status deve ser sucesso", function () {
> var json = pm.response.json();
> pm.expect(json.status).to.eql("sucesso");
> });

---

## Caso de Teste 03 - Sucesso

**Body (Request):**

> {
> "gate": "XOR",
> "a": 1,
> "b": 1
> }

**Testes (Postman - Tests):**

> pm.test("Status code deve ser 200", function () {
> pm.response.to.have.status(200);
> });
>
> pm.test("Saída deve ser 0", function () {
> var json = pm.response.json();
> pm.expect(json.saida).to.eql(0);
> });
>
> pm.test("Porta deve ser XOR", function () {
> var json = pm.response.json();
> pm.expect(json.gate).to.eql("XOR");
> });

---

## Caso de Teste 04 - Erro

**Body (Request):**

> {
> "gate": "NOR",
> "a": 1,
> "b": 0
> }

**Testes (Postman - Tests):**

> pm.test("Status code deve ser 400", function () {
> pm.response.to.have.status(400);
> });
>
> pm.test("Mensagem de porta inválida", function () {
> var json = pm.response.json();
> pm.expect(json.mensagem).to.eql("Porta lógica inválida");
> });

---

## Caso de Teste 05 - Erro

**Body (Request):**

> {
> "gate": "OR",
> "a": -1,
> "b": 1
> }

**Testes (Postman - Tests):**

> pm.test("Status code deve ser 400", function () {
> pm.response.to.have.status(400);
> });
>
> pm.test("Mensagem de entrada A inválida", function () {
> var json = pm.response.json();
> pm.expect(json.mensagem).to.eql("Entrada A inválida. Use 0 ou 1.");
> });

---

## Caso de Teste 06 - Erro

**Body (Request):**

> {
> "gate": "XOR",
> "a": 1,
> "b": 3
> }

**Testes (Postman - Tests):**

> pm.test("Status code deve ser 400", function () {
> pm.response.to.have.status(400);
> });
>
> pm.test("Mensagem de entrada B inválida", function () {
> var json = pm.response.json();
> pm.expect(json.mensagem).to.eql("Entrada B inválida. Use 0 ou 1.");
> });

---

## Caso de Teste 07 - Erro

**Body (Request):**

> {
> "gate": "",
> "a": 1,
> "b": 1
> }

**Testes (Postman - Tests):**

> pm.test("Status code deve ser 400", function () {
> pm.response.to.have.status(400);
> });
>
> pm.test("Código de erro deve ser GATE_INVALIDA", function () {
> var json = pm.response.json();
> pm.expect(json.codigoErro).to.eql("GATE_INVALIDA");
> });

---

## Caso de Teste 08 - Erro

**Body (Request):**

> {
> "gate": "AND",
> "a": 1
> }

**Testes (Postman - Tests):**

> pm.test("Status code deve ser 400", function () {
> pm.response.to.have.status(400);
> });
>
> pm.test("Mensagem de entrada B inválida", function () {
> var json = pm.response.json();
> pm.expect(json.mensagem).to.eql("Entrada B inválida. Use 0 ou 1.");
> });

---


