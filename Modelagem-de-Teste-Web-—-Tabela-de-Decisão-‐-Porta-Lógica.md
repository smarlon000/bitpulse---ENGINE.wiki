Tela: Simulador de Porta Lógica
URL: http://localhost:3000/

Condição / Regra | CT01 | CT02 | CT03 | CT04
              -- | --    | --  | --   | --
R1 — Porta AND   | S     | N   | N    | N
R2 — Porta OR    | N     | S   | N    | N
R3 — Porta NOT   | N     | N   | S    | N
R4 — Porta XOR   | N     | N   | N    | S
Resultado esperado | Saída AND calculada | Saída OR calculada | Saída NOT calculada | Saída XOR calculada


Casos de Teste Derivados da Tabela de Decisão
CT01 — Porta AND

Porta Lógica: AND
Entrada A: 0
Entrada B: 1

Resultado esperado:

{
  "saida": 0
}
CT02 — Porta OR

Porta Lógica: OR
Entrada A: 1
Entrada B: 0

Resultado esperado:

{
  "saida": 1
}
CT03 — Porta NOT

Porta Lógica: NOT
Entrada A: 0

Resultado esperado:

{
  "saida": 1
}
CT04 — Porta XOR

Porta Lógica: XOR
Entrada A: 1
Entrada B: 0

Resultado esperado:

{
  "saida": 1
}