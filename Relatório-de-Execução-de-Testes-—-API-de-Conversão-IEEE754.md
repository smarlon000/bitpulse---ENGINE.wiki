<html>
<body>
<!--StartFragment--><h1 data-start="0" data-end="60">Relatório de Execução de Testes — API de Conversão IEEE754</h1>
<h2 data-start="62" data-end="81">Endpoint testado</h2>
<p data-start="83" data-end="100"><strong data-start="83" data-end="100">POST /ieee754</strong></p>
<hr data-start="102" data-end="105">
<h2 data-start="107" data-end="128">Ambiente de Testes</h2>
<p data-start="130" data-end="260"><strong data-start="130" data-end="145">Ferramenta:</strong> Postman<br data-start="153" data-end="156">
<strong data-start="156" data-end="169">Ambiente:</strong> Local (localhost)<br data-start="187" data-end="190">
<strong data-start="190" data-end="203">Base URL:</strong> <a data-start="204" data-end="225" rel="noopener" target="_new" class="decorated-link" href="http://localhost:3000">http://localhost:3000</a><br data-start="225" data-end="228">
<strong data-start="228" data-end="249">Data de execução:</strong> 31/05/2026</p>
<hr data-start="262" data-end="265">
<h2 data-start="267" data-end="297">Casos de Teste e Evidências</h2>
<h3 data-start="299" data-end="354">CT01 — Conversão com número decimal positivo válido</h3>
<p data-start="356" data-end="460"><strong data-start="356" data-end="379">Resultado esperado:</strong> 200 OK — Sucesso<br data-start="396" data-end="399">
<strong data-start="399" data-end="420">Resultado obtido:</strong> 200 OK — Sucesso<br data-start="437" data-end="440">
<strong data-start="440" data-end="451">Status:</strong> Aprovado</p>
<p data-start="462" data-end="502"><strong data-start="462" data-end="502">Evidência (Response Body - Postman):</strong></p>
<blockquote data-start="504" data-end="745">
<p data-start="506" data-end="745">{<br>
"status": "sucesso",<br>
"valor": 1.5,<br>
"ieee754": {<br>
"sinal": "0",<br>
"expoente": "01111111",<br>
"mantissa": "10000000000000000000000",<br>
"binario32": "00111111110000000000000000000000"<br>
},<br>
"timestamp": "2026-05-31T18:10:53.058Z"<br>
}</p>
</blockquote>
<hr data-start="747" data-end="750">
<h3 data-start="752" data-end="807">CT02 — Conversão com número decimal negativo válido</h3>
<p data-start="809" data-end="913"><strong data-start="809" data-end="832">Resultado esperado:</strong> 200 OK — Sucesso<br data-start="849" data-end="852">
<strong data-start="852" data-end="873">Resultado obtido:</strong> 200 OK — Sucesso<br data-start="890" data-end="893">
<strong data-start="893" data-end="904">Status:</strong> Aprovado</p>
<p data-start="915" data-end="955"><strong data-start="915" data-end="955">Evidência (Response Body - Postman):</strong></p>
<blockquote data-start="957" data-end="1200">
<p data-start="959" data-end="1200">{<br>
"status": "sucesso",<br>
"valor": -2.75,<br>
"ieee754": {<br>
"sinal": "1",<br>
"expoente": "10000000",<br>
"mantissa": "01100000000000000000000",<br>
"binario32": "11000000001100000000000000000000"<br>
},<br>
"timestamp": "2026-05-31T18:13:04.862Z"<br>
}</p>
</blockquote>
<hr data-start="1202" data-end="1205">
<h3 data-start="1207" data-end="1245">CT03 — Conversão com valor ausente</h3>
<p data-start="1247" data-end="1363"><strong data-start="1247" data-end="1270">Resultado esperado:</strong> 400 BAD REQUEST — Erro<br data-start="1293" data-end="1296">
<strong data-start="1296" data-end="1317">Resultado obtido:</strong> 400 BAD REQUEST — Erro<br data-start="1340" data-end="1343">
<strong data-start="1343" data-end="1354">Status:</strong> Aprovado</p>
<p data-start="1365" data-end="1405"><strong data-start="1365" data-end="1405">Evidência (Response Body - Postman):</strong></p>
<blockquote data-start="1407" data-end="1552">
<p data-start="1409" data-end="1552">{<br>
"status": "erro",<br>
"mensagem": "Campo valor é obrigatório",<br>
"codigoErro": "VALOR_AUSENTE",<br>
"timestamp": "2026-05-31T18:14:24.301Z"<br>
}</p>
</blockquote>
<hr data-start="1554" data-end="1557">
<h3 data-start="1559" data-end="1608">CT04 — Conversão com valor enviado como texto</h3>
<p data-start="1610" data-end="1726"><strong data-start="1610" data-end="1633">Resultado esperado:</strong> 400 BAD REQUEST — Erro<br data-start="1656" data-end="1659">
<strong data-start="1659" data-end="1680">Resultado obtido:</strong> 400 BAD REQUEST — Erro<br data-start="1703" data-end="1706">
<strong data-start="1706" data-end="1717">Status:</strong> Aprovado</p>
<p data-start="1728" data-end="1768"><strong data-start="1728" data-end="1768">Evidência (Response Body - Postman):</strong></p>
<blockquote data-start="1770" data-end="1933">
<p data-start="1772" data-end="1933">{<br>
"status": "erro",<br>
"mensagem": "Valor inválido. Informe um número decimal.",<br>
"codigoErro": "VALOR_INVALIDO",<br>
"timestamp": "2026-05-31T18:15:16.582Z"<br>
}</p>
</blockquote>
<hr data-start="1935" data-end="1938">
<h3 data-start="1940" data-end="1975">CT05 — Conversão com valor zero</h3>
<p data-start="1977" data-end="2081"><strong data-start="1977" data-end="2000">Resultado esperado:</strong> 200 OK — Sucesso<br data-start="2017" data-end="2020">
<strong data-start="2020" data-end="2041">Resultado obtido:</strong> 200 OK — Sucesso<br data-start="2058" data-end="2061">
<strong data-start="2061" data-end="2072">Status:</strong> Aprovado</p>
<p data-start="2083" data-end="2123"><strong data-start="2083" data-end="2123">Evidência (Response Body - Postman):</strong></p>
<blockquote data-start="2125" data-end="2364">
<p data-start="2127" data-end="2364">{<br>
"status": "sucesso",<br>
"valor": 0,<br>
"ieee754": {<br>
"sinal": "0",<br>
"expoente": "00000000",<br>
"mantissa": "00000000000000000000000",<br>
"binario32": "00000000000000000000000000000000"<br>
},<br>
"timestamp": "2026-05-31T18:17:42.146Z"<br>
}</p>
</blockquote>
<hr data-start="2366" data-end="2369">
<h3 data-start="2371" data-end="2407">CT06 — Conversão com valor vazio</h3>
<p data-start="2409" data-end="2525"><strong data-start="2409" data-end="2432">Resultado esperado:</strong> 400 BAD REQUEST — Erro<br data-start="2455" data-end="2458">
<strong data-start="2458" data-end="2479">Resultado obtido:</strong> 400 BAD REQUEST — Erro<br data-start="2502" data-end="2505">
<strong data-start="2505" data-end="2516">Status:</strong> Aprovado</p>
<p data-start="2527" data-end="2567"><strong data-start="2527" data-end="2567">Evidência (Response Body - Postman):</strong></p>
<blockquote data-start="2569" data-end="2714">
<p data-start="2571" data-end="2714">{<br>
"status": "erro",<br>
"mensagem": "Campo valor é obrigatório",<br>
"codigoErro": "VALOR_AUSENTE",<br>
"timestamp": "2026-05-31T18:19:35.521Z"<br>
}</p>
</blockquote>
<hr data-start="2716" data-end="2719">
<h2 data-start="2721" data-end="2734">Resultados</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Caso de Teste | Resultado
-- | --
CT01 | Aprovado
CT02 | Aprovado
CT03 | Aprovado
CT04 | Aprovado
CT05 | Aprovado
CT06 | Aprovado

</div></div>
<p data-start="2916" data-end="2977"><strong data-start="2916" data-end="2936">Total de testes:</strong> 6<br data-start="2938" data-end="2941">
<strong data-start="2941" data-end="2955">Aprovados:</strong> 6<br data-start="2957" data-end="2960">
<strong data-start="2960" data-end="2975">Reprovados:</strong> 0</p><!--EndFragment-->
</body>
</html>Relatório de Execução de Testes — API de Conversão IEEE754
Endpoint testado

POST /ieee754

Ambiente de Testes

Ferramenta: Postman
Ambiente: Local (localhost)
Base URL: http://localhost:3000/
Data de execução: 31/05/2026

Casos de Teste e Evidências
CT01 — Conversão com número decimal positivo válido

Resultado esperado: 200 OK — Sucesso
Resultado obtido: 200 OK — Sucesso
Status: Aprovado

Evidência (Response Body - Postman):

{
"status": "sucesso",
"valor": 1.5,
"ieee754": {
"sinal": "0",
"expoente": "01111111",
"mantissa": "10000000000000000000000",
"binario32": "00111111110000000000000000000000"
},
"timestamp": "2026-05-31T18:10:53.058Z"
}

CT02 — Conversão com número decimal negativo válido

Resultado esperado: 200 OK — Sucesso
Resultado obtido: 200 OK — Sucesso
Status: Aprovado

Evidência (Response Body - Postman):

{
"status": "sucesso",
"valor": -2.75,
"ieee754": {
"sinal": "1",
"expoente": "10000000",
"mantissa": "01100000000000000000000",
"binario32": "11000000001100000000000000000000"
},
"timestamp": "2026-05-31T18:13:04.862Z"
}

CT03 — Conversão com valor ausente

Resultado esperado: 400 BAD REQUEST — Erro
Resultado obtido: 400 BAD REQUEST — Erro
Status: Aprovado

Evidência (Response Body - Postman):

{
"status": "erro",
"mensagem": "Campo valor é obrigatório",
"codigoErro": "VALOR_AUSENTE",
"timestamp": "2026-05-31T18:14:24.301Z"
}

CT04 — Conversão com valor enviado como texto

Resultado esperado: 400 BAD REQUEST — Erro
Resultado obtido: 400 BAD REQUEST — Erro
Status: Aprovado

Evidência (Response Body - Postman):

{
"status": "erro",
"mensagem": "Valor inválido. Informe um número decimal.",
"codigoErro": "VALOR_INVALIDO",
"timestamp": "2026-05-31T18:15:16.582Z"
}

CT05 — Conversão com valor zero

Resultado esperado: 200 OK — Sucesso
Resultado obtido: 200 OK — Sucesso
Status: Aprovado

Evidência (Response Body - Postman):

{
"status": "sucesso",
"valor": 0,
"ieee754": {
"sinal": "0",
"expoente": "00000000",
"mantissa": "00000000000000000000000",
"binario32": "00000000000000000000000000000000"
},
"timestamp": "2026-05-31T18:17:42.146Z"
}

CT06 — Conversão com valor vazio

Resultado esperado: 400 BAD REQUEST — Erro
Resultado obtido: 400 BAD REQUEST — Erro
Status: Aprovado

Evidência (Response Body - Postman):

{
"status": "erro",
"mensagem": "Campo valor é obrigatório",
"codigoErro": "VALOR_AUSENTE",
"timestamp": "2026-05-31T18:19:35.521Z"
}

Resultados
Caso de Teste	Resultado
CT01	Aprovado
CT02	Aprovado
CT03	Aprovado
CT04	Aprovado
CT05	Aprovado
CT06	Aprovado

Total de testes: 6
Aprovados: 6
Reprovados: 0