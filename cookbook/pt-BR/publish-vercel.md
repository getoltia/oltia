# 4. Publicar na Vercel

- **Você precisa de:** o `index.html` da [receita 1](create-site-claude-code.md), uma conta na Vercel e Node.js 22 ou mais novo
- **Custo:** grátis no Hobby, só para uso pessoal e não comercial. Site que vende precisa do Pro (US$ 20 por mês)

## 1. Instale e entre na sua conta

```sh
npm i -g vercel
vercel login
```

## 2. Cole no Claude Code

```text
Publique esta pasta na Vercel com a CLI e me dê o endereço.
Antes, confirme que não há senha, chave nem arquivo .env nela.
```

## 3. Confira

Abra o endereço no celular.

## Para atualizar

```text
Publique a nova versão em produção com vercel --prod.
```

Sem `--prod`, a Vercel cria uma prévia e o site no ar não muda.

Fontes: [CLI da Vercel](https://vercel.com/docs/cli/deploy) · [plano Hobby](https://vercel.com/docs/plans/hobby) · [termos](https://vercel.com/legal/terms)
