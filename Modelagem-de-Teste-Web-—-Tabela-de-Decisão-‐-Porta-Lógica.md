<html>
<body>
<!--StartFragment--><html><head></head><body><p>Para ficar no mesmo padrão das suas outras páginas da Wiki:</p><h1>Modelagem de Teste de Interface — Tabela de Decisão</h1><p><strong>Tela:</strong> Simulador de Porta Lógica<br><strong>URL:</strong> <a href="http://localhost:3000/">http://localhost:3000/</a></p><hr><h2>Tabela de Decisão</h2>
Condição / Regra | CT01 | CT02 | CT03 | CT04
-- | -- | -- | -- | --
R1 — Porta AND | S | N | N | N
R2 — Porta OR | N | S | N | N
R3 — Porta NOT | N | N | S | N
R4 — Porta XOR | N | N | N | S
Resultado esperado | Saída AND calculada | Saída OR calculada | Saída NOT calculada | Saída XOR calculada

<hr><h2>Casos de Teste Derivados da Tabela de Decisão</h2><h3>CT01 — Porta AND</h3><p><strong>Porta Lógica:</strong> AND<br><strong>Entrada A:</strong> 0<br><strong>Entrada B:</strong> 1</p><p><strong>Resultado esperado:</strong></p><blockquote><p>{<br>"saida": 0<br>}</p></blockquote><hr><h3>CT02 — Porta OR</h3><p><strong>Porta Lógica:</strong> OR<br><strong>Entrada A:</strong> 1<br><strong>Entrada B:</strong> 0</p><p><strong>Resultado esperado:</strong></p><blockquote><p>{<br>"saida": 1<br>}</p></blockquote><hr><h3>CT03 — Porta NOT</h3><p><strong>Porta Lógica:</strong> NOT<br><strong>Entrada A:</strong> 0</p><p><strong>Resultado esperado:</strong></p><blockquote><p>{<br>"saida": 1<br>}</p></blockquote><hr><h3>CT04 — Porta XOR</h3><p><strong>Porta Lógica:</strong> XOR<br><strong>Entrada A:</strong> 1<br><strong>Entrada B:</strong> 0</p><p><strong>Resultado esperado:</strong></p><blockquote><p>{<br>"saida": 1<br>}</p></blockquote><hr>
</body>
</html>