# Servidor

`POST https://suap.ifrn.edu.br/json/rh/servidor/`

_Usado em https://suap.ifrn.edu.br/patrimonio/inventario_busca/_

## Body

```js

q: jose
control: {"data": "eJx1VFlvGzcQTuPI1rFaW3EQu0XSAy1QG0iE/oUeCZAYUNM0QJ8CgtqlREYUueERSw8B2oe6ETBAUZT9vx1yddlq94U7w7nn+/jrnX9eHNxKH3xSvqFqrPvlsD/VJZO2b9/K/lvPzDxA46d0/h3Ofwvvwxk0kkmAluFL6wDNn5l5J0pt0AxyKgW1xLBRob1yyalpVwYXH8GR9bQiI68KoRU1Qkdlt2LWakpGwoqCRs1+rcFfD6065pRWMRzvwJf/WXJJHbXO+MJ5w7Cu1nfUsld0KNmm/raLMlF0ygIG6tRiio+yH/KM9+DOcy3U2off5xlkFTVMubUlP0Fl6w3aETevWID2s8HgycvPn//4bBCWF4WO07m71SqpnCGiDHBcd1e3u9Jehd8xTnIdCSbR7GSnz3SBUTtEalou7XDstw0P/AAObyQLf4SXuCDlpUxzWEBvJKRjhpW4Ikkd2oYBtt3lH6+77fIHOIYTPB/yT/ln/Iv1erYK5V/xr/kZdJ5uLRKObraV8vNHC/44Jsm3kuSYpItJ8mWSb+D29cjZixTraY0IaG9KuBbUQ7tGR5r2BzhiM2xPUVmvCnHwHvdRr3kNoNe4QcozPDLKu3h0Kc/xyKmHrGQj6qVbB1zJ2pTMCDVGXc86qkpqym1l5i1OdZX1T5xGPWoiLLFOFJM5jr9p/bCm1gL2LZOscOEcGpccVxL+h4rLy9Yv8RygfgPnZsGFLBGZ4XWA0x1vqfXEVwiXxpMZxUxrvz3JUftgx4HNKqSOxYXi9d73Wm5cejgQVdNLG0LNGGmQp03t15tCnLFZIT0SPW3oCt2uAmTau8q7JVQ5h8aSQznsOwzDXFTexeCOCmUJHY8NG1OHYPVD2DNY6ALuDQWClRlcqzNU2ZE2U4s9+yGFFroqFqvCkr8d/BDgQKUAZYrQSeMjhaQWk76C5thoX5HhPAygmdYX/8+hKfUlIsRMwsUtaHEx5rWEVqXA/Smc3wIOV/9kycRzBENaI8GaiK/KVDmc7iiJ0pdUxBgPd+/sRFTI6GISi4Z7uwZ6hJm2gypNJmy+SZgv7xKrU5TWlM5IySrHw0UDuu+o9AyRuMJchyqlXXoBEkfub+SlEfZvY/+nZPeqoAVneNcu9HQoFI3TH0C+kZAIEos4qjVIjIh6weLAGkhRQ2POXvq7ke6YXNOuMmW1NjE5RslreWuDkanMxKctvo2RlGd/hQ8IwWOy8+illrsId4mgIytG5itFxBd1mPVwpdHVxo3UvCLxqY4oxBcFH8wuz5kf9v8Fth7rlw==:HqNqJP7iYkYvMq9up-MXuJpXbzGcmbju8u8M2yYBMaU"}
search_fields: pessoa_fisica__search_fields_optimized,matricula
```

### search_fields

- nome
- matricula
- cpf
- username
- pessoa_fisica__search_fields_optimized

## Resultado


```js
[
    {
        "id": 1145,
        "html": "<div class=\"person\">             <div class=\"photo-circle\">                 <img src=\"/media/fotos/75x100/1145.FAIOXbV3tnJ0.jpg\" alt=\"Foto de [NOME SERVIDOR]\" />             </div>             <dl><dt class=\"sr-only\">Nome</dt><dd><strong>[NOME SERVIDOR]</strong> (Mat. 1234567)</dd><dt class=\"sr-only\">Setor</dt><dd><span title=\"INST FED EDU CIEN TEC DO RN\">IFRN</span> &rarr; <span class=\"admin-setor-uo\" title=\"REITORIA\">RE</span> &rarr; <span class=\"admin-setor-uo\" title=\"DIREÇÃO-GERAL DO CAMPUS NATAL-CENTRAL\">DG/CNAT</span> &rarr; <span class=\"admin-setor\" title=\"Diretoria Acadêmica de Gestão e Tecnologia da Informação\">DIATINF/CNAT (Diretoria Acadêmica de Gestão e Tecnologia da Informação)</span></dd><dt class=\"sr-only\">Cargo</dt><dd>PROFESSOR ENS BASICO TECN TECNOLOGICO (CMEBT) - 707001</dd></dl>         </div>         ",
        "text": "[NOME SERVIDOR] (1234567)"
    },
    {
        "id": 173668,
        "html": "<div class=\"person\">             <div class=\"photo-circle\">                 <img src=\"/media/fotos/75x100/173668.rDT2zx8UAbEK.jpg\" alt=\"Foto de [NOME SERVIDOR]\" />             </div>             <dl><dt class=\"sr-only\">Nome</dt><dd><strong>[NOME SERVIDOR]</strong> (Mat. 1234567)</dd><dt class=\"sr-only\">Setor</dt><dd><span title=\"INST FED EDU CIEN TEC DO RN\">IFRN</span> &rarr; <span class=\"admin-setor-uo\" title=\"REITORIA\">RE</span> &rarr; <span title=\"DIRETORIA DE GESTÃO DE PESSOAS \">DIGPE</span> &rarr; <span class=\"admin-setor\" title=\"Coordenação de Atenção à Saúde do Servidor\">COASS (Coordenação de Atenção à Saúde do Servidor)</span></dd><dt class=\"sr-only\">Cargo</dt><dd>TECNOLOGO-FORMACAO (PCIFE) - 701081</dd></dl>         </div>         ",
        "text": "[NOME SERVIDOR] (1234567)"
    }
]

```