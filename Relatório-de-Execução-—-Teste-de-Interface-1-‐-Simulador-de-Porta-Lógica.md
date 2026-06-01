<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Relatório de Execução — Teste de Interface 1 - Simulador de Porta Lógica</h1><h2>Ambiente de Testes</h2>
Item | Valor
-- | --
Ferramenta | Robot Framework
Biblioteca | SeleniumLibrary
Navegador | Google Chrome
Ambiente | Localhost
URL | http://localhost:3000
Data de execução | 31/05/2026

<h3>Conclusão</h3><p>Os testes automatizados da interface do Simulador de Porta Lógica foram executados com sucesso utilizando Robot Framework e SeleniumLibrary. Foram validados diferentes comportamentos das portas lógicas disponíveis na aplicação (AND, OR, NOT e XOR), e todos os resultados retornados corresponderam aos valores esperados. Não foram identificadas falhas durante a execução dos cenários, resultando em 100% de aprovação dos testes realizados.</p></body></html><!--EndFragment-->
</body>
</html># Relatório de Execução — Teste de Interface 1 - Simulador de Porta Lógica

## Ambiente de Testes

| Item             | Valor                                          |
| ---------------- | ---------------------------------------------- |
| Ferramenta       | Robot Framework                                |
| Biblioteca       | SeleniumLibrary                                |
| Navegador        | Google Chrome                                  |
| Ambiente         | Localhost                                      |
| URL              | [http://localhost:3000/](http://localhost:3000) |
| Data de execução | 31/05/2026                                     |

---

## Evidências dos Casos de Teste

| Caso de Teste                       | Resultado Esperado | Resultado Obtido | Status   |
| ----------------------------------- | ------------------ | ---------------- | -------- |
| CT01 — Porta OR com entradas 1 e 0  | "saida": 1         | "saida": 1       | Aprovado |
| CT02 — Porta NOT com entrada 0      | "saida": 1         | "saida": 1       | Aprovado |
| CT03 — Porta XOR com entradas 1 e 0 | "saida": 1         | "saida": 1       | Aprovado |
| CT04 — Porta AND com entradas 0 e 1 | "saida": 0         | "saida": 0       | Aprovado |

---

## Evidências das Respostas Obtidas

### CT01 — Porta OR com entradas 1 e 0

> {
> "status": "sucesso",
> "gate": "OR",
> "entradas": {
> "a": 1,
> "b": 0
> },
> "saida": 1
> }

---

### CT02 — Porta NOT com entrada 0

> {
> "status": "sucesso",
> "gate": "NOT",
> "entradas": {
> "a": 0
> },
> "saida": 1
> }

---

### CT03 — Porta XOR com entradas 1 e 0

> {
> "status": "sucesso",
> "gate": "XOR",
> "entradas": {
> "a": 1,
> "b": 0
> },
> "saida": 1
> }

---

### CT04 — Porta AND com entradas 0 e 1

> {
> "status": "sucesso",
> "gate": "AND",
> "entradas": {
> "a": 0,
> "b": 1
> },
> "saida": 0
> }

---


---


---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 4               | 4         | 0          |

### Conclusão

Os testes automatizados da interface do Simulador de Porta Lógica foram executados com sucesso utilizando Robot Framework e SeleniumLibrary. Foram validados diferentes comportamentos das portas lógicas disponíveis na aplicação (AND, OR, NOT e XOR), e todos os resultados retornados corresponderam aos valores esperados. Não foram identificadas falhas durante a execução dos cenários, resultando em 100% de aprovação dos testes realizados.