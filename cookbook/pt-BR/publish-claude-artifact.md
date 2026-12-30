# 2. Publicar com o Claude

- **Você precisa de:** o `index.html` da [receita 1](create-site-claude-code.md) e um plano Pro, Max, Ultra, Team ou Enterprise, com login pelo claude.ai (`/login`). Chave de API não serve
- **Custo:** incluído no plano
- **Não use para:** página com formulário que envia dados

## 1. Cole no Claude Code

```text
Publique o index.html como um artifact e me dê o link.
Embuta as imagens no arquivo.
```

## 2. Libere para outras pessoas

A página nasce privada.

1. Abra o link no navegador.
2. Clique em **Share**, no topo.
3. Escolha o acesso público, que abre para qualquer pessoa com o link.

## 3. Confira

Abra o link em uma janela anônima. Ele deve abrir sem pedir login.

## Deu erro?

| Problema | Faça isto |
|---|---|
| Só você consegue abrir | Repita o passo 2 |
| Não aparece a opção pública | No Team e no Enterprise vem desligada. Um dono da organização libera em **Organization settings → Artifacts → External sharing** |
| As imagens sumiram | Peça: "embuta as imagens no arquivo e publique de novo" |
| O formulário não envia | O artifact não se comunica com outros servidores. Use a [Oltia](publish-oltia.md) ou um link de WhatsApp |

Fonte: [artifacts no Claude Code](https://code.claude.com/docs/en/artifacts)
