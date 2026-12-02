# 148 · Anúncios do Google (AdSense) nos locais de anúncio

Cada local de anúncio do site pode mostrar **os seus banners** ou **os anúncios do Google AdSense**. A escolha é
feita local por local, no **Gerenciar > Banners**, na seção **"Locais de anúncio"**.

## Como usar

1. No AdSense, vá em **Anúncios > Por bloco de anúncios** e crie dois blocos de **display**: um horizontal e um
   vertical.
2. De cada bloco, copie o número do `data-ad-slot` (algo como `1234567890`).
3. No Gerenciar > Banners > Locais de anúncio, cole os números em **"Bloco horizontal do AdSense"** e **"Bloco
   vertical do AdSense"**.
4. Na tabela, escolha **Google** ou **Meus banners** em cada local, ou use "Todos no Google" e "Todos com meus
   banners".
5. Clique em **Salvar locais**. As páginas passam a usar a escolha nova em até um minuto.

Cada local tem um formato: os das laterais são **verticais**, e os outros são **horizontais**. Um local marcado como
Google, mas sem o número do bloco do formato dele, continua mostrando os seus banners. A seção avisa quando isso
acontece.

**Meus banners** funciona como antes: sorteia entre os banners cadastrados no ar daquele formato, pelo peso, e conta
exibições e cliques para os relatórios. Sem nenhum banner no ar, aparece o "Anuncie aqui".

## No site

- O script do AdSense (`adsbygoogle.js?client=ca-pub-2437851028446332`) está no `<head>` de todas as páginas, como o
  AdSense pede para aprovar o site.
- `ads.txt` na raiz do site (`/ads.txt`), com a linha da conta do AdSense, também pedida pelo Google.
- Um local do Google recebe o bloco do AdSense (`<ins class="adsbygoogle">`) do formato dele, e o anúncio só é pedido
  quando o local aparece na tela.
- Trocar de página numa lista sorteia de novo os seus banners, mas não troca o anúncio do Google: as regras do AdSense
  não permitem recarregar anúncios sozinho.
- Se o Google não tiver anúncio para mostrar, o local fica escondido em vez de deixar um espaço vazio.
- **Anúncios automáticos:** o próprio AdSense pode pôr anúncios em outros lugares da página. Isso é ligado ou
  desligado no painel do AdSense, em Anúncios > Por site.

## Segurança (Content-Security-Policy)

O `vercel.json` passou a liberar os domínios dos anúncios do Google: `pagead2.googlesyndication.com`,
`*.googlesyndication.com`, `*.adtrafficquality.google`, `fundingchoicesmessages.google.com`,
`partner.googleadservices.com` e `*.doubleclick.net`.

Esses domínios entram onde cada recurso é carregado: scripts, conexões e quadros (os anúncios aparecem dentro de
`iframe`). Também entrou `style-src 'self' 'unsafe-inline'`, porque o AdSense põe estilos direto nos elementos.

## Servidor

- `GET /api/banners/no-ar` devolve também `google: { cliente, blocos, lugares }`. Só entram os locais que têm o bloco
  do formato.
- `PUT /api/banners/google` (só o dono) salva `{ blocos: { horizontal, vertical }, lugares: [...] }` em
  `configuracoes` (chave `anuncios_do_google`).
- O bloco precisa ser só o número. Locais que não existem, ou que já saíram do site, são ignorados.

## Arquivos alterados

| Arquivo | O que mudou |
|---------|-------------|
| `api/_banners.js` | `LUGARES_ATUAIS`, `formatoDoLugar`, `lerAnunciosDoGoogle`, `CLIENTE_DO_ADSENSE`; rota `PUT /api/banners/google`; o Google no `no-ar` e na lista do Gerenciar |
| `src/main/resources/public/app.js` | `anuncioDoGoogle` (o bloco do AdSense no local); `arrumarBanners` escolhe entre o Google e os banners; seção `locaisDeAnuncio` no Gerenciar |
| `src/main/resources/public/app.css` | o bloco do Google no local (vertical até 600 px; some sem anúncio) e a seção do Gerenciar |
| `src/main/resources/public/index.html` | o script do AdSense no `<head>` |
| `src/main/resources/public/ads.txt` | novo: a linha da conta do AdSense |
| `vercel.json` | domínios do AdSense liberados no Content-Security-Policy |
| `test-api/banners.test.mjs` | teste da escolha dos locais e dos blocos |
