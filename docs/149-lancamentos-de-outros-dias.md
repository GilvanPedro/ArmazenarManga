# 149 · Lançamentos de outros dias da semana

A aba **"Lançam hoje"** ganhou uma linha de abas com os dias da semana, de segunda a domingo, para ver os mangás que
lançam capítulo em outro dia.

- A aba abre sempre no **dia de hoje**, que é marcado com o selo **"HOJE"**. O dia vem do relógio do aparelho de
  quem está vendo.
- Cada dia tem endereço próprio: `#/hoje/QUARTA`, `#/hoje/SEXTA` etc. O de hoje continua `#/hoje`. Um dia inválido no
  endereço abre o de hoje.
- **Hoje** funciona como antes: aparecem os mangás com status **Lendo** que lançam hoje, e quem já teve o capítulo
  marcado depois da meia-noite sai da lista.
- **Nos outros dias** aparecem todos os mangás com status **Lendo** que lançam naquele dia. Não há o filtro de "já
  lido hoje", que só faz sentido para o dia de hoje.
- Vendo outro dia, a aba principal "Lançam hoje" continua marcada, e clicar nela volta para o dia de hoje.
- Sem nenhum mangá, a mensagem diz o dia, como "Nenhum lançamento em sexta-feira".

O servidor não mudou: a rota `GET /api/mangas/lancamentos?dia=...` já aceitava qualquer dia, e o `desde` (o filtro de
já lido) agora só vai quando o dia é hoje.

Testado no Chromium com mangás em dias diferentes: hoje, quarta, um dia vazio, a volta pela aba principal e um dia
inválido no endereço.

## Arquivos alterados

| Arquivo | O que mudou |
|---------|-------------|
| `src/main/resources/public/app.js` | `telaHoje(dia)`: as abas dos dias e o dia escolhido; `carregarHoje` com o filtro de já lido só para hoje; rota `#/hoje/DIA` |
| `src/main/resources/public/app.css` | as abas dos dias, mais discretas que as principais, e o selo "HOJE" |
