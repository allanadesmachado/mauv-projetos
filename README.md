# MAUV · Projetos

Espaço de gestão de projetos da MAUV Tech & Design: vários projetos, visão geral de todos, quadro kanban, calendário (mês e semana), metas e marcos, e uma seção de ideias.

É um site estático (um único `index.html`), sem servidor nem banco de dados.

## Onde ficam os dados

Os dados ficam salvos no navegador (localStorage). Na primeira visita, o app carrega o plano inicial do lançamento a partir de `dados-iniciais.json`. Para levar seus dados para outro aparelho ou guardar uma cópia, use **Baixar backup** e **Restaurar backup** na barra lateral.

## Rodar localmente

Abra uma pasta com um servidor estático qualquer, por exemplo:

```
npx http-server .
```
