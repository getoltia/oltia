# 3. Publicar no GitHub Pages

- **Você precisa de:** o `index.html` da [receita 1](create-site-claude-code.md), uma conta no GitHub e a [CLI do GitHub](https://cli.github.com)
- **Custo:** grátis
- **Não use para:** negócio online ou loja virtual. O GitHub não permite

## 1. Entre na sua conta

```sh
gh auth login
```

## 2. Cole no Claude Code

```text
Publique este site no GitHub Pages usando o gh.
Crie um repositório público chamado meu-site, só com os arquivos do site.
Antes do push, confirme que não há senha, chave nem arquivo .env.
Ative o Pages na branch main, pasta raiz, e me dê o endereço.
```

No plano grátis, o repositório precisa ser público: qualquer pessoa vê o código.

## 3. Confira

Abra `https://SEU-USUARIO.github.io/meu-site/`. Pode levar até 10 minutos.

## Para atualizar

```text
Faça o commit e o push das mudanças.
```

## Deu erro?

| Problema | Faça isto |
|---|---|
| 404 depois de 10 minutos | No repositório: **Settings → Pages → Source: Deploy from a branch → main, / (root) → Save** |
| As imagens sumiram | Peça: "use caminhos relativos nas imagens" |

Fonte: [limites do GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)
