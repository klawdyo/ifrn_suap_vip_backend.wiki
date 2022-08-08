# Métodos HTTP

## Curso por campus

Mostra a listagem de cursos por campus

Usado em:

- https://suap.ifrn.edu.br/edu/enviar_mensagem/

```
POST https://suap.ifrn.edu.br/json/edu/cursocampus/

{
  control: {"data": "eJx1VN9rE0EQrsS0SdOmrS1aRJ8EaV7yH/ig1adCQRF8Ksvc7Sa3zWb33B9t8yCoD7WBARHX/9fZu1xTjQZCdmZn5pv95pt8vv/ra3ut+uBjfg56bIY8G04NF8oN3Uc1/BiEnUVsv61+f8bBl/gpHmG7Com4J3howvNgnXERe8fpcAzTMjjKwD4oCY5ZMcpN0J7ycYfSWBWf12En9xx267gplBRS9PDZPxvi4MF5G3IfrCC07itw4j1kSiy72/TJZhqmIhXq1WZVnuyQOdyssXKjXLzBXXHlhdWg6hgqSz1266ymnTP6gsMtLkYQlL9NbWxjubBSj8m35zxoDpbfdW4FJ/ht/e8Rd0dSESqTjjkv88kszrHjQlYzPsd1J5TIfRxg+7IQVsT/TGhx2f2Qfk/Jv+ShkxdScSt0PIt4uJKtjJmEkjhsv7kCQrrNa6mCvE9WEsRVSZw7aTRdt46NWqbsESG6nouxDOw4MY2PVkqMpFA8iYQpA5xVZhJJixQRiw1sg5cXJn6L7+I1Fb6OuGWCL4NfhBYvKGQxSFz3BCR8cj4geA9SOwbjsRVj8CLOQ4YtW6QxHWRSkcvSiL0F7UbGTh2xEjLALqVqkfqmNl6evo64oasCvKrQqwhmuQJHoM+xM7YmlCybxVPsVANO5wF2lLkktdhJPFnDbiHHRW1RFJc0YU0Mz3GnObMFEwOSSzVoRj2xUPKqczxccTJtLkGmGk9X79xElsRoPklN48FqgBkR0t2i2rCJmC0B+4s7K1T9dOxO4YpxUfoinrRx+wJUEKTVRpU90Np4GldSA+3Lw6W9CKL3u/T+Q7Z6lUNeCLrbzM00kxoS+6fYX1q0Koqa2K09tDppL6RIhLVpXS0kzL3q9BfcPvvD2yBt1d5qq1OVfm3fmWDaZWEtYSVtprU9+hFvSIL7rN5VuqnoaZ68TQuhSHSs2dl+40j6Ak+oO43HlMs0Vm8eOzck2Fj9s4Rs+Bvinj74:Qso4te2cTy6EYugSvXhI0hQh86y1v7cVEUreGPMEl-Y"},

  q: "texto",
  filter_pks: {
    "diretoria__setor__uo__in":"6",
    "diretoria__in":"",
    "modalidade_id__in":"15;19;16;4;10;8;2;9;17;11;12;13;14"
  },
  search_fields: "codigo,codigo_academico,descricao,descricao_historico"
}
```

### Parâmetros de filtro

| código                     | descrição        |
| -------------------------- | ---------------- |
| diretoria__setor__uo__in   | ID do campus     |
| diretoria__in              | ID da diretoria  |
| modalidade_id__in          | ID da modalidade |

### Resultado

```js
{
    "total": 2,
    "items": [
        {
            "id": 377,
            "html": "05114 - Técnico de Nível Médio em Meio Ambiente, na Forma Integrado (2012) - Campus Ipanguaçu (CAMPUS IPANGUAÇU)",
            "text": "05114 - Técnico de Nível Médio em Meio Ambiente, na Forma Integrado (2012) - Campus Ipanguaçu (CAMPUS IPANGUAÇU)"
        },
        {
            "id": 403,
            "html": "05117 - Técnico de Nível Médio em Meio Ambiente, na Forma Subsequente [2012] - Campus Ipanguaçu (CAMPUS IPANGUAÇU)",
            "text": "05117 - Técnico de Nível Médio em Meio Ambiente, na Forma Subsequente [2012] - Campus Ipanguaçu (CAMPUS IPANGUAÇU)"
        }
    ]
}


```

## Turmas por curso

```
POST https://suap.ifrn.edu.br/json/edu/turma/

{
  control: {"data": "eJx1Uk1rGzEQDaRu7cRxbFpKKOQeX/wfCr0FDIVCT0XMrma9qrXSRh+1fSi0lxKDoJQov6x/qKNdb+zWdC+refNmnmb0vj17/H160nzhDf8MaqFnPJtVmqO0M3snZ3cezSaG3vvm/xCn3+PXeBN6DSWGCXLf0Z03FVjifkgH4oYRSAGWGSxy7ZWjyjBooQrqFJ21Ua6ljfdhjGuHRoFkDYy2KXCQSewKhhwL8NI9lXSxNhyNUAvCJtaB4mD4ITj0FvlT358xjAshSY0Jy6wT+XITt6FvfdYOvA3PLUrMXZyG3qpEg/E/C9olBx/Tf074fkn9vBSSG1TxExFyrRQ11CaG07fzdzG8ULgAhzxufRbOmz4sl2BtLK9Df2G0r1m2ifPQb+ZI52noS72iZZhlvD0Jg1IsyjYiFhc0iKIrb8Nld2aFQMktFU7aeVihDfM1J2HiXR2BTOkViNTj+jhnl6JmUufLdOnw6pigC1I6bKo0W+JmLzja5QzKdvQwqGDNONaujLe9cPEFpEd6km7556CUduCEVo0dXu/jHYnmt2n+K3acyiEvkXJnua4yoSBtfx5G+4gcIekS4xYhh6TnF5gW1iM3Gkiak+b0j9xL9hfaKQ1btDFt6jJq44MXTJZFY0hLauDJnTe/4v2PSB1bS1KmWU838gWuawlCsc6aow6gDVfgSPWyQ3Tdlfls9gc+apKP:B1CfujWURj_xXYss8DDoIX4Q6BBW8mhPzDu1PAJYSL4"},

  q: "texto",
  filter_pks: {
   "curso_campus__diretoria__setor__uo__in":"6",
   "curso_campus__diretoria__in":"",
   "curso_campus__modalidade_id__in":"",
   "ano_letivo__pk":"70",
   "curso_campus__in":"377"
  }
  search_fields: codigo,descricao
}


```

### Parâmetros de filtro

| código                                 | descrição        |
| -------------------------------------- | ---------------- |
| curso_campus__diretoria__setor__uo__in | ID do campus     |
| curso_campus__diretoria__in            | ID da diretoria  |
| curso_campus__modalidade_id__in        | ID da modalidade |
| ano_letivo__pk                         | ID do ano        |
| curso_campus__in                       | ID do campus     |

### Resultado

```js
{
    "total": 33,
    "items": [
        {
            "id": 3066,
            "html": "<div style=\"overflow: hidden\"><div style=\"float: left\"> 20161.1.05114.1M<br/><span class=\"disabled\">Técnico de Nível Médio em Meio Ambiente, Técnico Integrado, 1º Período, Turno Matutino (2016)</span> </div> </div> ",
            "text": "20161.1.05114.1M"
        },
        {
            "id": 15642,
            "html": "<div style=\"overflow: hidden\"><div style=\"float: left\">20181.1.05114.1M<br/><span class=\"disabled\">Técnico de Nível Médio em Meio Ambiente, Técnico Integrado, 1º Período, Turno Matutino (2018)</span></div></div>",
            "text": "20181.1.05114.1M"
        }
    ]
}
```

## Diários por turma

```
POST https://suap.ifrn.edu.br/json/edu/diario/

{
control: {
  "data": "eJx1VVtvIzUUXsimTZpkpu0ubLViYQVCtEjkP0CLtN2KIKqVeCrWyYwTe+PYs7708rASPFBayRJCmN/I3+DYM7lA2D7Ucy7+zrG/7zg/P/zr7+0H6c8/LV+DnKphOR7OVUmFGZo3YvjGUX0TfPuHtP4Zjn4Jb8Ohb6eU4Pdp6RbpJQfNlQl+6yR9YbbPQHAwRNNJoZy0ae8O7iF1cjh7z3ejaZ2eQ7TyaBVOG1XAvHIm+gb1Bk2t0jxltU38DmcPnO/WFeZQRXDW85/97zlKsGCsdgVWothj9xsw9BWMBV0dasdGm0iY04BAvdpM+Gi7Meuzff/wpeJyuYc9YX3fr0BTaZeZ7ACd3deYR+xNRYPfOR2Nvj1//vL701FoAoUS2EUnnZvwMvj38d9t+BWTU3zCqUDvk43DpABu7RGhoGzy8KZbeEmBbft2fZW/hXOEl06IdMZ7vzfhwlJNSyRDgOVKhhEeacCeLk8yYM/wiAe4fsw+Yc99nnggNRGxSfZp7JB9zg7ZkW+/SoV8fz0r1WVf3bNhBM/WwDMEHyB41oD3l4RuIPeOI+JxDei7K+Zr8LsaPF8DzxE8Q/C8Ae8kfWwAd0+WUCxf79T5nVpGiZY7v0uv8a4kiJpTFMxbbKTWw1JpF0g1sD4ufWADXAbAMlwyYDkuOTg8JJ2AE3aJu7CVLqnmcoq+PWNBlqDLdWffGWRqUfz34Hdr+gg3xFhezG6Q0o5x43o+7/2WoYIWNiAvVwxpDu+Y5ybY/TGuI/Sv5N8pGBclKjlcBP/FO4Q3TOrB3oRSM1dFfs5rz+lqKnxLMIx8tIFBryucPoPiw3DrWInVlj28I1lPKDIHeoqTlLEXtxi8RZEpZytnG7mzF77dDFvmtywmUxud+whhgUtDYDrVdIpthXs39i2N7VyE72gL/OMxj+1q5NZqkGai9DwG3Rh8F/dLGhvA7r4enQS/LRNKmWB66fJIIcBg5Z98Z6qVq8j4Jox8J5EXv498R6grlIme4QPlu4xPWW1hVsmRPYk83fl88U2akT5CKSQSCfZEXFWm9v3BhpNIdQXcYuzZZszMeIXkFLPYtH+8maAmWGkdVCoyozerglkTa5hO7HxQqHmlJL5yNL7OmhdOgI5TsbOKRLMv+SUVhErDpUKHMezLmAVYRVDLL6MTX+05XJOSVpaFs7YfXIJwFJW90HAPpFQ2vVJp9D5c2U0S3qiJN3pANkMFFIxiLLY25hIinyOfrSwcLIEH3a09KOY4RZxGCto4+Rpizb309Z9yj8i/vItK/dqbHoiIktX2mibi5FOt0+BAGYf88I9wh8p+RDYe5nTkAc6KQC2TxYRnC0dULFismi88qlptawaTxF+RqGt8qPBRH+As5dSNh/8AM6gj2A==:akBOQalMx47BE9rmdiF97A1SDOCmY7l8fj-TNpMSzTY"
},

  filter_pks: {
    "turma__curso_campus__diretoria__setor__uo__in":"6",
    "turma__curso_campus__diretoria__in":"",
    "turma__curso_campus__modalidade_id__in":"",
    "turma__curso_campus__in":"377",
    "ano_letivo__pk":"70",
    "turma__in":"38485"
  },

  q: "texto",
  search_fields: "componente_curricular__componente__sigla,id,componente_curricular__componente__descricao"

}

```

### Parâmetros de filtro

| código                                          | descrição        |
| ----------------------------------------------- | ---------------- |
| turma__curso_campus__diretoria__setor__uo__in   | ID do campus     |
| turma__curso_campus__diretoria__in              | ID da diretoria  |
| turma__curso_campus__modalidade_id__in          | ID da modalidade |
| turma__curso_campus__in                         | ID do curso      |
| ano_letivo__pk                                  | ID do ano        |
| turma__in                                       | ID da turma      |

### Resultado

```js
{
    "total": 11,
    "items": [
        {
            "id": 100042,
            "html": "100042 - TIN.0159 - Arte II(30H)  - Médio [30 h/40 Aulas]",
            "text": "100042 - TIN.0159 - Arte II(30H)  - Médio [30 h/40 Aulas]"
        },
        {
            "id": 100043,
            "html": "100043 - TIN.0164 - Sociologia II(30H)  - Médio [30 h/40 Aulas]",
            "text": "100043 - TIN.0164 - Sociologia II(30H)  - Médio [30 h/40 Aulas]"
        }
    ]
}
```

## Alunos por diário

Listagem de alunos em uma determinada turma.

```
POST https://suap.ifrn.edu.br/json/edu/aluno/

control: {"data": "eJx1VFtvG0UYLU2c2PHajdsSImgRUqXSUMmPfS83KYlkIELiqRqNd8eerccz27mQ+KESPBBiaSSEGH4Q/4wzs2s7xXRfZr/LfLdzvvll9+9/9u6kz39cvKZyqobFeDhXBRNmaN6I4RvH9CL41g/p/Cuc/Brehme+lVyCH7DCrdypcFIZ+L6MP/D1fSpKaohmk1w5adPNDm6Q5BrOP/C9ihmjKJmUpsxp1HSos5w4w3Q4v+MgphBzWsXbvOuf/G+ZBbXUWO1y6zRDDZ0vqWE/0rFgm5oPbJSJpHMWEKhbiyk+ZDfmGT/0u2eqlOs7/EOe+ayimkm79uRHUHZew4/YRcWCPzgdjb65+Ozsu9NRaAy5Eqji8J3uSFmEdcOV1VG+Dr/hfroyKZmAw0db/SUDonWJULRo/DDdHUwy8H2e/R4ugm9LJ0RqeOkHk1JYplmB0QtqSyXDCP31+PG6rR7/BP0e4XzEH/NP/X6ceKrwblMWf8Kf+ruaB599n2r+tsbI7yZwYlL+xQ1/jsjOH9QwpbZv/CG7QnpJRT0zAPIWg6nnvUbyFUZJeYYjo7yHo0edzwo2oU7YdaSVrHTBdCmn0A2MpbKguritzFBUsU73B2Zfz4CUhhhb5rMF5tI2blwTeun3DBMst+HEty45ZhXeswCNsfNTPEfQbwjVznkpCnAjvAr+8/fgNkwQoDah1MxVwLF3UWtOzQiQbcLtCA7ro6047KoCpw1QhHnnK3XrygBzkjXvlSZUT8HPjL+4hvEauClnK2cbxvAXvtVQOPN7Fs7MRuV9hLC0lIbQ6VSzKUoLSzf2OxrlLP3DcRmr1QDTairNROm5QcNuTH0HVyWLuVHYy9HXwe/LFKBIEbppdiQX1CDpmW9PtXIVGS/CyLcTdvH/xLeFugQv9Awb7zu8nPJagldRAjwJmJb+3uqfNAtxAiYkDAlqIq4qUuX+eEtJpLqkZYzxeNtmZmUFbPJZLNo/3HZQE2S6HVQqMmOLTcJ+Y2uAhqYzp1ekYJXl4bzlez/juWOg4YpwXSqlsmkv02YcbeTGCf2b2P8x2TblNOcMtoNczcelpHH6I9/fSNgCgSIOaw2YFylfsjiwFhZT05hzkP7+k+4BeUe7ypTV2rS/MUq/lm8hGNeUaZ1YTou4kc/+DDeg4AOy9RSllnsgtQDpyGod+ytF5Be1yHpvpVHV5lqzRSS+mJGFeEdA+B5z4+G/3qK1nA==:179Y-QzuqEUSObmh8RlvMNFc1XGlII_Zb4e4pLtonfk"},

  q: "texto",
  filter_pks: {
    "curso_campus__diretoria__setor__uo__in":"6",
    "curso_campus__diretoria__in":"","curso_campus__in":"6",
    "matriculaperiodo__matriculadiario__diario__turma__pk__in":"38485",
    "matriculaperiodo__matriculadiario__diario__pk__in":"98869",
    "situacao__id__in":"1",
    "ano_letivo__pk":"70"
  }
  search_fields: pessoa_fisica__search_fields_optimized,matricula

```

### Parâmetros de filtro

| código                                                     | descrição       |
| ---------------------------------------------------------- | --------------- |
| curso_campus__diretoria__setor__uo__in                     | ID do campus    |
| curso_campus__diretoria__in                                | ID da diretoria |
| matriculaperiodo__matriculadiario__diario__turma__pk__in   | ID da turma     |
| matriculaperiodo__matriculadiario__diario__pk__in          | ID do diário    |
| situacao__id__in                                           | ID da situação  |
| ano_letivo__pk                                             | ID do ano       |

### Resultado

```js
{
    "total": 2,
    "items": [
        {
            "id": 313527,
            "html": "<div class=\"person\">             <div class=\"photo-circle\">                 <img src=\"/media/alunos/75x100/313527.02GajlhP5QMa.png\" alt=\"Foto de [NOME COMPLETO DO ALUNO] (20221053060000)\" />             </div>             <dl><dt class=\"sr-only\">Nome</dt><dd><strong>[NOME COMPLETO DO ALUNO] (20221053060000)</strong></dd><dt class=\"sr-only\">Curso</dt><dd>05306 - Técnico de Nível Médio em Agroecologia, na Forma Integrado (2012) - Campus Ipanguaçu (CAMPUS IPANGUAÇU)</dd><dt class=\"sr-only\">Caracterização</dt><dd class=\"true\">Realizou caracterização</dd><dt class=\"sr-only\">Inscrição</dt><dd class=\"false\">Não inscrito em programa</dd></dl>         </div>",
            "text": "[NOME COMPLETO DO ALUNO] (20221053060000)"
        },
        {
            "id": 313504,
            "html": "<div class=\"person\">             <div class=\"photo-circle\">                 <img src=\"/media/alunos/75x100/313504.Dvij2k5poXE7.jpg\" alt=\"Foto de [NOME COMPLETO DO ALUNO] (20221053060000)\" />             </div>             <dl><dt class=\"sr-only\">Nome</dt><dd><strong>[NOME COMPLETO DO ALUNO] (20221053060000)</strong></dd><dt class=\"sr-only\">Curso</dt><dd>05401 - Técnico de Nível Médio em Informática, na Forma Integrado (2012) - Campus Ipanguaçu (CAMPUS IPANGUAÇU)</dd><dt class=\"sr-only\">Caracterização</dt><dd class=\"true\">Realizou caracterização</dd><dt class=\"sr-only\">Inscrição</dt><dd class=\"false\">Não inscrito em programa</dd></dl>         </div>",
            "text": "[NOME COMPLETO DO ALUNO] (20221053060000)"
        }
    ]
}
```

# Dados

Listagem com os dados usados pelos filtros


## Campus
Lista dos _Campi _

| ID  | Sigla  | Descrição                   |
| --- | ---    | ---------                   |
|  8  | AP     | Apodi                       |
|  7  | CA     | Caicó                       |
| 13  | CAL    | Cidade Alta                 |
| 41  | CANG   | Canguaretama                |
| 45  | CM     | Ceará Mirim                 |
|  3  | CN     | Currais Novos               |
|  1  | CNAT   | Natal Central               |
|  6  | IP     | Ipanguaçu                   |
|  9  | JC     | João Câmara                 |
| 55  | JUC    | Jucurutu                    |
| 47  | LAJ    | Lajes                       |
| 10  | MC     | Macau                       |
|  4  | MO     | Mossoró                     |
| 16  | NC     | Nova Cruz                   |
| 48  | PAAS   | Parelhas                    |
| 15  | PAR    | Parnamirim                  |
| 11  | PF     | Pau dos Ferros              |
| 12  | SC     | Santa Cruz                  |
| 17  | SGA    | São Gonçalo                 |
| 43  | SPP    | São Paulo do Potengi        |
| 14  | ZL     | Zona Leste                  |
|  2  | ZN     | Zona Norte                  |




## Modalidades

| ID  | Descrição              |
| --- | ---------------------- |
| 15  | Aperfeiçoamento        |
| 19  | Bacharelado            |
| 16  | Doutorado              |
| 4   | Engenharia             |
| 10  | Especialização         |
| 8   | FIC                    |
| 2   | Licenciatura           |
| 9   | Mestrado               |
| 17  | Proeja FIC Fundamental |
| 18  | Técnico Concomitante   |
| 11  | Técnico Integrado      |
| 12  | Técnico Integrado EJA  |
| 13  | Técnico Subsequente    |
| 14  | Tecnologia             |

## Situações do Aluno

Listagem de situações possíveis para a matrícula do aluno como um todo

| ID  | Descrição                       |
| --- | ------------------------------- |
| 8   | Afastado                        |
| 13  | Aguardando Colação de Grau      |
| 16  | Aguardando ENADE                |
| 15  | Aguardando Seminário            |
| 10  | Cancelado                       |
| 20  | Cancelamento Compulsório        |
| 97  | Cancelamento por Desligamento   |
| 98  | Cancelamento por Duplicidade    |
| 14  | Certificado ENEM                |
| 5   | Concludente                     |
| 6   | Concluído                       |
| 18  | Egresso                         |
| 12  | Estagiario (Concludente)        |
| 9   | Evasão                          |
| 7   | Falecido                        |
| 19  | Formado                         |
| 17  | Intercâmbio                     |
| 3   | Jubilado                        |
| 1   | Matriculado                     |
| 21  | Matrícula Vínculo Institucional |
| 100 | Não concluído                   |
| 102 | Não Concluído                   |
| 2   | Trancado                        |
| 99  | Trancado Voluntariamente        |
| 11  | Transferido Externo             |
| 4   | Transferido Interno             |
| 101 | Transferido SUAP                |

## Situações da Matrícula em um Período

Listagem de situações relativas a um período específico

| ID  | Descrição                       |
| --- | ------------------------------- |
| 5   | Afastado                        |
| 11  | Aprovado                        |
| 20  | Aproveit. Módulo                |
| 4   | Cancelada                       |
| 23  | Cancelamento Compulsório        |
| 97  | Cancelamento por Desligamento   |
| 98  | Cancelamento por Duplicidade    |
| 22  | Certificado ENEM                |
| 10  | Dependência                     |
| 1   | Em Aberto                       |
| 17  | Estágio e/ou Monografia         |
| 15  | Evasão                          |
| 19  | Fechado c/ Pendência            |
| 24  | Intercâmbio                     |
| 14  | Jubilado                        |
| 2   | Matriculado" checked="          |
| 21  | Matrícula Vínculo Institucional |
| 18  | Período Fechado                 |
| 16  | Rep. Falta                      |
| 12  | Reprovado                       |
| 3   | Trancada                        |
| 99  | Trancado Voluntariamente        |
| 9   | Transf. Curso                   |
| 100 | Transferido SUAP                |
| 6   | Transf. Externa                 |
| 7   | Transf. Instituição             |
| 8   | Transf. Turno                   |
| 13  | Vindo de Transferência          |

## Anos

| ID  | Descrição |
| --- | --------- |
| 68  | 2020      |
| 69  | 2021      |
| 70  | 2022      |
| 71  | 2023      |
