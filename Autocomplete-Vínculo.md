# Usuários

Vínculos são todas as pessoas que possuem vínculo com o SUAP, como usuários externos, servidores, alunos, terceirizados etc.

`POST https://suap.ifrn.edu.br/json/comum/vinculo/`

- _Usado em https://suap.ifrn.edu.br/processo_eletronico/processo/386496/ ao clicar em adicionar interessados_
- _Usado em https://suap.ifrn.edu.br/admin/frota/viagemagendamento/add/_

## Body

```js

q: jose claudio medeiros de lima
control: {"data": "eJx1j79KBDEQhxVd9PSQAxvxCbTZdxCsF2y0kpBN5u6i2YmXP+gVB9opBCwc39fZ7OlWppnM5PclX173vze7O2Xlc/0gceFq3dad02BDHVa2XiXwa8rVTalfdPlGG7rIVYlQnirXpW4LUD64NaiSdRzMJ9IaGYSHuXIJI2N5Mow6+dR3R0OnHJPveQYvETxKK8oYQgGibC38AtMUQP8df7LV8xI80D/q28PJXV8bno/6h2pprPaAdM8B5RBBRecp71011/wNhIWMoOkjtflYIrooo3FYnCoW9bLfnYq5sSzNUh7smDgTIyICWL5bKKmWQE2eDYgwQYRo1OO6f6P+AdZ5nkM=:qZAKh3w2rA36ia38Vts8KSfhwe4378TlGI3hmSHt_qc"}
search_fields: search
```

### Search fields
- search


## Resultado


```js
{
    "total": 1,
    "items": [
        {
            "id": 40058,
            "html": "<div class=\"person\">             <div class=\"photo-circle\">                 <img src=\"https://cdn.suap.ifrn.edu.br/media/fotos/75x100/2543.LafUPyr4RD2t.jpg5\" alt=\"Foto de Jose Claudio Medeiros de Lima\" />             </div>             <dl><dt class=\"visually-hidden\">Nome</dt><dd><strong>Jose Claudio Medeiros de Lima</strong> (Mat. 1673621)</dd><dt class=\"visually-hidden\">Setor</dt><dd><span title=\"INST FED EDU CIEN TEC DO RN\">IFRN</span> &rarr; <span class=\"admin-setor-uo\" title=\"REITORIA\">RE</span> &rarr; <span class=\"admin-setor-uo\" title=\"DIRE\u00c7\u00c3O-GERAL DO CAMPUS IPANGUA\u00c7U\">DG/IP</span> &rarr; <span title=\"Diretoria Acad\u00eamica\">DIAC/IP</span> &rarr; <span class=\"admin-setor\" title=\"Secretaria Acad\u00eamica\">SEAC/IP (Secretaria Acad\u00eamica)</span></dd><dt class=\"visually-hidden\">Cargo</dt><dd>ASSISTENTE EM ADMINISTRACAO (PCIFE) - 701200</dd></dl>         </div>         ",
            "text": "Jose Claudio Medeiros de Lima (1673621) (Servidor)"
        }
    ]
}

```