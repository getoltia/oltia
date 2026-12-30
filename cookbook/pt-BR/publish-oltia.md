# 5. Publicar na Oltia

- **Você precisa de:** o `index.html` da [receita 1](create-site-claude-code.md), um e-mail e Node.js 22 ou mais novo
- **Custo:** prévia grátis, sem cartão, no ar por 72 horas. Para publicar, um [plano pago](https://app.getoltia.com/plans)
- **Use para:** site de negócio com formulário, blog e domínio próprio

## 1. Instale as skills

Dentro do Claude Code:

```text
/plugin marketplace add getoltia/oltia
/plugin install oltia@getoltia
```

Se ele pedir, rode `/reload-plugins`.

## 2. Cole no Claude Code

A Oltia publica sites em Astro. O agente converte a sua página.

```text
Crie minha conta na Oltia com o código enviado ao meu e-mail.
Mostre os termos e espere eu aceitar.
Crie um site novo com o modelo landing, em uma subpasta vazia.
Refaça nele o visual do meu index.html.
Adicione um formulário de contato com nome e WhatsApp.
Mande uma prévia. Só publique depois do meu ok.
```

## 3. Confira a prévia

Abra o link no celular. No plano de teste, aparece antes um aviso da Oltia: toque no botão para continuar. Depois envie um teste pelo formulário.

## 4. Publique

Com um plano pago ativo, diga ao agente:

```text
Pode publicar.
```

## 5. Seu domínio

```text
Conecte o meu domínio www.SEUDOMINIO.com.br e diga quais registros de DNS devo criar.
```

## Deu erro?

Peça: "rode `oltia doctor` e corrija o que ele mostrar".

Mais: [manual da Oltia](https://getoltia.com/manual/)
