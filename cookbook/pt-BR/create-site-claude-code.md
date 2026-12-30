# 1. Criar um site com o Claude Code

- **Você precisa de:** um plano pago do Claude (o Pro custa US$ 20 por mês) ou uma conta do Console
- **Você termina com:** um `index.html` pronto para publicar

## 1. Instale

macOS, Linux ou WSL:

```sh
curl -fsSL https://claude.ai/install.sh | bash
```

Windows (PowerShell):

```powershell
irm https://claude.ai/install.ps1 | iex
```

## 2. Abra uma pasta

Em um terminal novo:

```sh
mkdir meu-site
cd meu-site
claude
```

Entre na sua conta quando o navegador abrir.

## 3. Instale a skill de design

Dentro do Claude Code:

```text
/plugin install frontend-design@claude-plugins-official
```

Se ele pedir, rode `/reload-plugins`.

## 4. Cole isto, com os seus dados

```text
Crie um site para [NEGÓCIO], em [CIDADE].
Público: [PARA QUEM É].
Ação principal: [O QUE A PESSOA DEVE FAZER].
Seções: abertura, serviços, como funciona, perguntas, contato.

Um único index.html, com CSS e JavaScript dentro. Sem framework.
Precisa funcionar bem no celular.
Use a skill frontend-design.
Não invente telefone, preço nem depoimento: escreva [PREENCHER].
Mostre o plano primeiro. Só escreva o código depois do meu ok.
```

## 5. Confira

```text
Abra o index.html no meu navegador.
Liste o que ainda está como [PREENCHER], links quebrados e qualquer senha ou chave no código.
```

**Agora publique:** com o [Claude](publish-claude-artifact.md), no [GitHub Pages](publish-github-pages.md), na [Vercel](publish-vercel.md) ou na [Oltia](publish-oltia.md).

Fonte: [instalação do Claude Code](https://code.claude.com/docs/en/setup)
