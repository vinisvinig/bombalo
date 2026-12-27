---
title: "Trocar de site sem perder posição no Google"
description: Site novo não precisa custar tuas posições no Google. Vê como fazer mapa de URLs, redirecionamento 301 e usar a mudança de endereço.
date: 2026-12-27
category: SEO
image: migracao-de-site-sem-perder-posicao.jpg
image_alt: Trocar de site sem perder posição no Google
---

Tu decidiu trocar o site. Visual novo, plataforma nova, talvez até domínio novo. Aí, duas semanas depois do lançamento, o telefone para de tocar e ninguém entende por quê. Na maioria das vezes o culpado não é o design: é uma migração feita sem plano, que jogou fora anos de trabalho no Google.

A boa notícia é que dá pra trocar de site sem perder o que tu conquistou. Só que isso se decide antes de publicar, não depois.

## Por que um site novo pode sumir do Google

O Google guarda tuas páginas pelo endereço, a URL. Se a página de "Direito de família" morava em `/servicos/familia` e agora mora em `/direito-de-familia`, para o Google são duas coisas diferentes. A antiga começa a dar erro, a nova começa do zero, e todos os links que outros sites faziam pra ti apontam pro nada.

Imagina um escritório de direito de família no centro de Porto Alegre que lança o site novo com todas as URLs trocadas e nenhum aviso. Quem achava o escritório pelo Google cai numa página de erro. O Google, por sua vez, leva um tempo até entender onde foi parar cada coisa. Esse "tempo" é onde o cliente vai pro concorrente.

## O que conta como migração

A documentação do Google sobre mudança de site trata como migração qualquer troca que muda as URLs: passar de HTTP para HTTPS, trocar de domínio (de `escritoriosilva.com` para `silvaadvocacia.com.br`, por exemplo) ou mudar a estrutura dos caminhos dentro do mesmo domínio.

Trocar só de hospedagem, sem mudar nenhum endereço, é outro caso, com cuidados mais simples. O que dá trabalho é quando os endereços mudam.

## O mapa de URLs: a parte que ninguém quer fazer

Antes de tudo, tu precisa de uma lista com todas as URLs do site antigo. O Google sugere juntar essa lista a partir do sitemap, das páginas com mais tráfego, dos registros do servidor e do próprio sistema do site. Imagens e arquivos também entram.

Depois, ao lado de cada URL antiga, tu escreve para onde ela vai no site novo. Uma planilha com duas colunas resolve:

- `/servicos/familia` → `/direito-de-familia`
- `/equipe` → `/sobre`
- `/contato.html` → `/contato`

Parece burocracia, e é. Mas é esse mapa que garante que nada vai se perder. Se uma página antiga não tem equivalente no site novo, decide conscientemente o que fazer com ela, em vez de descobrir depois.

## Redirecionamento 301: o aviso de mudança de endereço

O redirecionamento 301 é um aviso permanente: "esta página mudou para lá". Quem acessa a URL antiga, gente ou robô do Google, é levado automaticamente para a nova. É como deixar um recado na porta da sala antiga dizendo pra onde o consultório mudou.

O Google recomenda redirecionamentos permanentes feitos no servidor, da URL antiga para a nova. Alguns pontos que a documentação deixa claros:

- **Redireciona direto pro destino final.** Nada de URL antiga que leva pra outra, que leva pra outra. Cadeia de redirecionamento só atrasa.
- **Não joga tudo na página inicial.** Mandar dezenas de páginas antigas para a home, sem relação com o conteúdo, pode ser tratado pelo Google como um erro "soft 404", ou seja, como se a página simplesmente não existisse mais.
- **Redirecionamento permanente não te faz perder força.** Segundo o Google, redirecionamentos 301 e outros permanentes não causam perda de PageRank, que é a "força" que os links passam.
- **Mantém os redirecionamentos por muito tempo.** A orientação é deixá-los no ar em geral por pelo menos um ano, e o próprio Google sugere considerar mantê-los indefinidamente, pensando em quem ainda tem o link antigo salvo.

## Trocou de domínio? Usa a ferramenta de mudança de endereço

Se a migração inclui troca de domínio, o Search Console tem a ferramenta de mudança de endereço. Ela avisa o Google de que o site antigo virou o novo e ajuda a transferir os resultados de busca.

Alguns detalhes que pegam muita gente:

- Ela serve **só para troca de domínio ou subdomínio**. Para passar de HTTP para HTTPS, para trocar www por sem www no mesmo domínio ou para mudar caminhos, não precisa: o Google diz que vai entender sozinho com os redirecionamentos.
- Tu precisa ser proprietário das **duas** propriedades no Search Console, a antiga e a nova.
- O redirecionamento 301 da página inicial antiga para a nova precisa estar funcionando antes.
- O Google dá destaque ao site novo e repassa os sinais por 180 dias depois que tu inicia a mudança. Por isso, mantém os redirecionamentos por pelo menos esse prazo, e por mais tempo se as URLs antigas ainda recebem visitas do Google.

E um conselho que não está em manual, mas é bom senso: não deixa o domínio antigo vencer. Se ele cair na mão de outra pessoa, os redirecionamentos acabam junto.

## Checklist de migração

Usa esta lista como roteiro antes, durante e depois de publicar:

1. **Antes:** monta a lista de todas as URLs antigas e o mapa para as novas.
2. **Antes:** confere se o site novo não está bloqueado com `noindex` ou com regra no [robots.txt](/blog/sitemap-e-robots-txt/) usada durante o desenvolvimento.
3. **Antes:** garante que cada página nova tenha a [tag canonical](/blog/conteudo-duplicado-e-canonical/) apontando para ela mesma.
4. **No lançamento:** ativa os redirecionamentos 301 conforme o mapa e testa uma por uma as páginas mais importantes.
5. **No lançamento:** atualiza os [links internos](/blog/links-internos/) do site para as URLs novas, em vez de depender do redirecionamento.
6. **No lançamento:** envia o sitemap novo no Search Console. O Google recomenda manter o antigo por um tempo para acompanhar a transição.
7. **Se trocou de domínio:** usa a ferramenta de mudança de endereço para todas as variações do domínio antigo.
8. **Depois:** atualiza o endereço onde tu controla: [Perfil da Empresa no Google](/blog/perfil-da-empresa-no-google/), redes sociais, assinatura de e-mail, cadastros em entidades e anúncios.
9. **Depois:** acompanha no Search Console as páginas indexadas e os erros nas semanas seguintes. O post [Página não aparece no Google?](/blog/pagina-nao-indexada/) ajuda a ler o relatório.

## Quanto tempo leva pra estabilizar

Vai ter oscilação, e isso é normal. O Google avisa que, para sites de porte médio, pode levar algumas semanas ou mais até as URLs novas aparecerem no lugar das antigas, e sites maiores demoram mais. A migração só termina de fato quando o Google visitou todas as URLs antigas e novas pelo menos uma vez.

O que não é normal é perder tudo e não recuperar. Isso quase sempre aponta para redirecionamento faltando, página bloqueada ou conteúdo importante que sumiu na troca. Se tu está atualizando o site para melhorar, não apaga justamente as páginas que traziam cliente.

## Resumindo

Trocar de site é uma decisão boa quando o antigo já não te representa. O que derruba posição não é a mudança em si, e sim mudar endereços sem avisar o Google: sem mapa de URLs, sem 301 e sem acompanhar depois.

Vai trocar de site nos próximos meses? Fala com a Bombalo antes de publicar: na [análise grátis](/#analise) a gente olha o teu site atual e te diz o que precisa ser preservado, com resposta em até 24 horas.

## Fontes

- [Google Search Central: mudar de site com alteração de URLs](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)
- [Google Search Central: redirecionamentos e a Pesquisa Google](https://developers.google.com/search/docs/crawling-indexing/301-redirects)
- [Search Console Help: ferramenta de mudança de endereço](https://support.google.com/webmasters/answer/9370220?hl=en)
