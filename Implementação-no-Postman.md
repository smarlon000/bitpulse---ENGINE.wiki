# Implementação de Teste no Postman — Conversor IEEE 754

## Implementação no Postman

**POST** [http://localhost:3000/ieee754](http://localhost:3000/ieee754)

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
> "valor": 1.5
> }

**Testes (Postman - Tests):**

> pm.test("Status code deve ser 200", function () {
> pm.response.to.have.status(200);
> });
>
> pm.test("Status deve ser sucesso", function () {
> var json = pm.response.json();
> pm.expect(json.status).to.eql("sucesso");
> });
>
> pm.test("Valor retornado deve ser 1.5", function () {
> var json = pm.response.json();
> pm.expect(json.valor).to.eql(1.5);
> });

---

## Caso de Teste 02 - Sucesso

**Body (Request):**

> {
> "valor": -2.75
> }

**Testes (Postman - Tests):**

> pm.test("Status code deve ser 200", function () {
> pm.response.to.have.status(200);
> });
>
> pm.test("Sinal deve ser 1 (negativo)", function () {
> var json = pm.response.json();
> pm.expect(json.ieee754.sinal).to.eql("1");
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
> "valor": 0
> }

**Testes (Postman - Tests):**

> pm.test("Status code deve ser 200", function () {
> pm.response.to.have.status(200);
> });
>
> pm.test("Valor deve ser zero", function () {
> var json = pm.response.json();
> pm.expect(json.valor).to.eql(0);
> });
>
> pm.test("Status deve ser sucesso", function () {
> var json = pm.response.json();
> pm.expect(json.status).to.eql("sucesso");
> });

---

## Caso de Teste 04 - Erro

**Body (Request):**

> {
> }

**Testes (Postman - Tests):**

> pm.test("Status code deve ser 400", function () {
> pm.response.to.have.status(400);
> });
>
> pm.test("Mensagem de valor ausente", function () {
> var json = pm.response.json();
> pm.expect(json.mensagem).to.eql("Campo valor é obrigatório");
> });

---

## Caso de Teste 05 - Erro

**Body (Request):**

> {
> "valor": ""
> }

**Testes (Postman - Tests):**

> pm.test("Status code deve ser 400", function () {
> pm.response.to.have.status(400);
> });
>
> pm.test("Código de erro deve ser VALOR_AUSENTE", function () {
> var json = pm.response.json();
> pm.expect(json.codigoErro).to.eql("VALOR_AUSENTE");
> });

---

## Caso de Teste 06 - Erro

**Body (Request):**

> {
> "valor": "25.8"
> }

**Testes (Postman - Tests):**

> pm.test("Status code deve ser 400", function () {
> pm.response.to.have.status(400);
> });
>
> pm.test("Código de erro deve ser VALOR_INVALIDO", function () {
> var json = pm.response.json();
> pm.expect(json.codigoErro).to.eql("VALOR_INVALIDO");
> });
>
> pm.test("Mensagem de valor inválido", function () {
> var json = pm.response.json();
> pm.expect(json.mensagem).to.eql("Valor inválido. Informe um número decimal.");
> });

---

