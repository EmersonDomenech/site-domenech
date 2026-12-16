# domenech.workers.dev

Site institucional da **Domenech Automações** — automações de ERP, painéis
financeiros sob medida, robôs de coleta e apps para pequenas e médias empresas.

Site estático puro: um único `index.html`, sem build, sem dependências, sem
framework. Hospedado no Cloudflare Workers (static assets).

## Estrutura

```
public/
  index.html        página única: hero, automação animada, tour do painel,
                    demonstração navegável, como funciona, FAQ, contato
  painel/           painel financeiro de demonstração, navegável
  telas/            as dez telas do painel, em PNG
  og-v3.png         imagem de pré-visualização de link (o card com o logo)
  icone.png         favicon
  _headers          cache de um ano nos estáticos
wrangler.jsonc      configuração do deploy
```

## Publicar

Push na `main`. O Cloudflare monta e publica sozinho.

Manualmente, se precisar:

```sh
npx wrangler deploy
```

## Sobre os dados da demonstração

O painel em `public/painel/` usa a empresa **fictícia Aurora Comercial**. Todos
os números, clientes, bancos, fornecedores e pessoas são inventados, e cada tela
leva um aviso dizendo isso. Nenhum dado de cliente real aparece neste
repositório.
