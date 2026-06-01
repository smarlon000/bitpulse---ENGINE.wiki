<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Relatório de Resultados da Execução — IEEE754</h1><h2>Ambiente de Testes</h2>
Item | Valor
-- | --
Ferramenta | Robot Framework
Biblioteca | SeleniumLibrary
Navegador | Google Chrome
Ambiente | Localhost
URL | http://localhost:3000
Data de execução | 31/05/2026

<h3>Conclusão</h3><p>Os testes automatizados da funcionalidade de Conversão IEEE754 foram executados com sucesso utilizando Robot Framework e SeleniumLibrary. Foram validados cenários envolvendo números positivos, negativos e o valor zero, confirmando que a aplicação realiza corretamente a conversão para o padrão IEEE 754 de 32 bits. Todos os resultados obtidos corresponderam aos resultados esperados, não sendo identificadas falhas durante a execução dos testes. O índice de aprovação foi de 100%.</p></body></html><!--EndFragment-->
</body>
</html># Relatório de Resultados da Execução — IEEE754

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

| Caso de Teste                  | Resultado Esperado                              | Resultado Obtido                                | Status   |
| ------------------------------ | ----------------------------------------------- | ----------------------------------------------- | -------- |
| CT01 — Número positivo (1.5)   | "sinal": "0"                                    | "sinal": "0"                                    | Aprovado |
| CT02 — Número negativo (-2.75) | "sinal": "1"                                    | "sinal": "1"                                    | Aprovado |
| CT03 — Valor zero (0)          | "binario32": "00000000000000000000000000000000" | "binario32": "00000000000000000000000000000000" | Aprovado |

---

## Evidências das Respostas Obtidas

### CT01 — Número positivo (1.5)

> {
> "status": "sucesso",
> "valor": 1.5,
> "ieee754": {
> "sinal": "0",
> "expoente": "01111111",
> "mantissa": "10000000000000000000000",
> "binario32": "00111111110000000000000000000000"
> }
> }

---

### CT02 — Número negativo (-2.75)

> {
> "status": "sucesso",
> "valor": -2.75,
> "ieee754": {
> "sinal": "1",
> "expoente": "10000000",
> "mantissa": "01100000000000000000000",
> "binario32": "11000000001100000000000000000000"
> }
> }

---

### CT03 — Valor zero (0)

> {
> "status": "sucesso",
> "valor": 0,
> "ieee754": {
> "sinal": "0",
> "expoente": "00000000",
> "mantissa": "00000000000000000000000",
> "binario32": "00000000000000000000000000000000"
> }
> }

---


---

## Comando de execução utilizado

> robot --outputdir testes/resultados/ieee754 testes/ieee754.robot

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 3               | 3         | 0          |

