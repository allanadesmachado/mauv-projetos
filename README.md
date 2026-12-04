# MAUV · Projetos

Espaço de gestão de projetos da MAUV Tech & Design: vários projetos, visão geral de todos, quadro kanban, calendário (mês e semana), metas e marcos, e uma seção de ideias.

É um site estático (um único `index.html`), sem servidor nem banco de dados.

## Onde ficam os dados

Você entra com e-mail e senha (a mesma conta MAUV usada na MAUV Academy). Os dados ficam salvos na sua conta, no Supabase (tabela `mauv_workspace`, uma linha por pessoa, protegida por RLS), e aparecem iguais em qualquer aparelho.

- Cada alteração é salva sozinha em menos de um segundo. Ao fechar ou trocar de aba, o que faltar é enviado na hora.
- Sem internet, tudo continua salvo no aparelho e vai para a conta assim que a conexão voltar.
- Ao voltar para a aba, o app busca o que foi alterado em outros aparelhos.
- **Baixar backup** e **Restaurar backup**, na barra lateral, geram e leem uma cópia em JSON.

Na primeira vez que alguém entra, a conta começa com o plano de `dados-iniciais.json`.

## Rodar localmente

```
npx http-server .
```
