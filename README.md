# portifolio-web

Site de portfólio de **Adrian Lopes**, desenvolvedor back-end Java.

HTML + CSS puro, sem framework e sem etapa de build. Publicado na Vercel.

## Estrutura

```
portifolio-web/
├── index.html            # página única (todas as seções)
├── assets/
│   ├── css/styles.css    # estilos; cores e fontes nas variáveis do :root
│   └── favicon.svg
├── vercel.json           # URLs limpas e cache dos assets
└── README.md
```

## Rodar localmente

Abra o `index.html` no navegador, ou sirva a pasta:

```bash
npx serve .
# ou
python -m http.server 8000
```

## Deploy na Vercel

1. Em vercel.com, **Add New → Project** e importe este repositório.
2. Framework Preset: **Other**. Build Command e Output Directory ficam vazios.
3. **Deploy**. Cada `git push` na `main` publica de novo automaticamente.

## Como editar

- **Textos e projetos:** direto no `index.html`. Cada projeto é um `<article class="card">`; copie um bloco para adicionar outro.
- **Cores:** variáveis `--bg`, `--ink` e `--accent` no topo do `styles.css`.
