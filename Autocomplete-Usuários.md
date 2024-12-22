# Usuários

Usuários são todos os que usam o SUAP, como servidores, alunos, estagiários e terceirizados cadastrados.

`POST https://suap.ifrn.edu.br/json/comum/user/`

Usado em:

- https://suap.ifrn.edu.br/centralservicos/listar_chamados_suporte/
- https://suap.ifrn.edu.br/admin/edu/solicitacaousuario/?tab=tab_pendentes
- https://suap.ifrn.edu.br/admin/demandas/demanda/ 

> Este autocomplete também é usado nas telas de visualização de chamado para adicionar interessados. Porém nesta tela os os dados do chamado estão inclusos no data.control, o que dá problema quando se tenta pesquisar usando o mesmo data-control em um chamado diferente.

## Body

```js

q: jose
control: {"data": "eJx9VF1vG0UULU0cx/YapQVKgYIoloBKyOIvhDQPSaUthAJP1Wi8O/GdZnbGnY9QPyC1D01r6Uo8MPxM/gN3Ztf2Qyh+8N29X3PnnHP35e7f//Ru5B9+Wj/jem6m9WzamFooN3XP1fR5EHYZsfdTtn/FB6/iH/Fb7OWUiEVlmtB0BRF3f3HCUha+z5XkjllxXpmgfa4Z8OCBhZTx6D0c50p2KXUVlEmevYVwzvD46Eag3Fzf8EUqhRFO/nO6mnvuvA2VD1bQ+YMfuBNP+EyJ7ahDn96Z5o2I1GjUvub+9B5mUMAB7p4aqTc18BEUWCy4FdpvMuEOOQfPKI/55UJEHJ6U5fHZl6ePT8qIoxw4l0LVNMfH16ZdR0ZMGV63iQmoXoYhQh9vyjq+iWcR7sNX2P+1wwV3M2ApcBVfx26AyhDaMMF+CjIqzLHhdoaI37xjhKkVl8I6Qdwo7gVljh5r8cTQ3xkxumW47QMPoAf7WHTZLYwl3l6/Z32svQdKNtKzCoyshGPeUCccdTgqqS/iCgdGMxpHeELwk2sz5og0OmL/6PDno8OHxwmkkVs2jfBWVlxRi/0mKC8XRPIKh3nMjt0J7oGsa6EpMOZVlfRk2xj2LzeItsnHOKx4BWtlHGPRcL2koVmycRVmuK+DUllNb/HWuVReWLpyvnqasSTxjOHuRjNj+IzEdIfsPfgcvkhEwtcwbknFmxYi7v3Yahwma0bhOxy0wk88wiT7vocSTlZwSicEHLa7kDl/iwfiBY2huWqFSaonjAetqDfr8pT0yqEgU3AYkxnzgAWJpd5U/Una+x3oQvEdm98FB78lW5J/q439CqSqidX49H+F1kpEGXMRFqT98VnrOXEl4bptd4vupts1Jrq4nVPuvWtdxYsF7bgj4Cm8c2S2DcAQ7OUVPV7RF8kEvwi+WwMosdctcIF7nnoLn5y36UTPpXaMz+dWzGks0syHG6+hHWGV4gRZUsKqa76jgDo53LFkKX8m04UskeEt1+7c2MYRJmHGcUC9tEg3orLD8iEpUOdz6iytEdfa+KyjzGCPaLU8PX3AriktZ9xl2xLmaE8q2rQk4LR4bQmTjjkvq4tlWoAOeJa+Cmkq0gXhNBZhNv0X5c1dlw==:QrsGcDGsBc7xSdHsB5OO77Mnwj-Q8c5PJ7gh4wLC6o4"}
search_fields: vinculo__pessoa__search_fields_optimized
```

### search_fields

- vinculo__pessoa__search_fields_optimized

## Resultado


```js
{
    "total": 1,
    "items": [
        {
            "id": 1571,
            "html": "[NOME] (0000000)",
            "text": "[NOME] (0000000)"
        }
    ]
}

```