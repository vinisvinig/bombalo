---
title: "Erro 404 e links quebrados: quando se preocupar"
description: Nem todo erro 404 é problema. Entende quando ignorar, quando redirecionar e como transformar a página de erro em algo útil pro cliente.
date: 2026-12-27
category: SEO, Links
image: erro-404-e-links-quebrados.jpg
image_alt: Erro 404 e links quebrados
---

Tu abriu o Search Console, viu uma lista de páginas com "404" e bateu o desespero. Calma. Uma parte desses erros não significa nada, e outra parte está, sim, fazendo tu perder cliente. O segredo é saber separar uma coisa da outra, em vez de sair redirecionando tudo pra página inicial.

## O que é um erro 404

Quando alguém tenta abrir um endereço que não existe no teu site, o servidor responde com um código. O 404 quer dizer "não encontrado". É o equivalente a bater na porta de uma sala que não existe mais no prédio.

Link quebrado é o outro lado da mesma moeda: um link, no teu site ou em outro, que aponta para um endereço que dá 404.

## 404 derruba o site no Google?

Não, pelo menos não do jeito que muita gente pensa. A central de ajuda do Search Console diz com todas as letras que erros 404 não prejudicam a indexação nem o ranqueamento do teu site. E diz mais: dá para ignorar com segurança os 404 de URLs que realmente não deveriam existir.

O que acontece é mais simples: o Google não indexa páginas que respondem 404. Se uma página que estava no Google passa a dar esse erro, ela sai do índice com o tempo, e o Google vai visitando cada vez menos aquele endereço.

Ou seja, o 404 em si não é castigo. O problema é quando ele aparece onde não devia.

## Quando o 404 é normal

Alguns casos não pedem ação nenhuma:

- **Página que tu tirou de propósito** e que não tem substituta. Um serviço que tu deixou de oferecer, uma promoção que acabou.
- **Endereços estranhos que nunca existiram**, digitados errado por alguém ou inventados por algum robô.
- **Links antigos de sites que ninguém mais visita.**

Aqui, deixar dar 404 é o comportamento certo. O Google inclusive recomenda que endereços inválidos respondam com um 404 de verdade, e não com uma página qualquer fingindo que deu tudo certo.

## Quando o 404 é problema de verdade

Agora, alguns 404 custam caro:

- **Página que mudou de endereço e ficou sem redirecionamento.** Se o conteúdo existe, só que em outra URL, quem chega pelo link antigo bate na parede. A orientação do Google é clara: se o conteúdo mudou de lugar, coloca um redirecionamento.
- **Página que tu mesmo enviou ao Google**, por exemplo no [sitemap](/blog/sitemap-e-robots-txt/), e que está dando erro. A ajuda do Search Console diz que esse tipo vale a pena corrigir.
- **Links quebrados dentro do teu próprio site.** Botão "Agende" que leva pro nada, menu apontando pra página apagada. Isso é falha tua, e quem paga é o cliente.
- **Link de outro site importante apontando pra página que sumiu.** Uma matéria do jornal local ou o site da tua entidade de classe falando de ti e levando pra um erro. Esses links valem ouro, como explica o post [Backlinks honestos](/blog/backlinks-honestos/).
- **Erro de digitação comum.** Se muita gente digita o endereço de um jeito errado parecido, o Google sugere redirecionar essas variações para a página certa.

Imagina uma clínica de fisioterapia em Canoas que reorganizou o site e mudou a página "Pilates" de lugar. O post no Instagram, o QR code no folder da recepção e o link no Perfil da Empresa continuam apontando pro endereço velho. Ninguém no Google castiga a clínica por isso, mas quem queria marcar aula desiste.

## O erro que piora tudo: mandar tudo pra home

A tentação é grande: "dá 404? Redireciona pra página inicial". Não faz isso.

O Google desaconselha mandar pessoas para outra página, como a home, em vez de responder 404 quando a página não existe. Quando muitas URLs antigas sem relação com o conteúdo são jogadas na página inicial, o Google pode tratar como um "soft 404": a página diz que está tudo bem, mas na prática não entrega o que a pessoa procurava. E a pessoa, que queria um assunto específico, cai numa página genérica e fica perdida.

Regra prática: redireciona só quando existe um equivalente de verdade. Se não existe, deixa dar 404 e capricha na página de erro.

## Como montar uma página 404 útil

A página de erro é a única que aparece justamente quando algo deu errado. Ela pode ser um beco sem saída ou uma placa de "por aqui". Uma boa página 404 tem:

- **Uma frase clara**, sem jargão: "Essa página não existe mais ou mudou de endereço."
- **O mesmo visual e menu do resto do site**, pra pessoa saber que continua no lugar certo.
- **Atalhos para o que mais procuram:** serviços principais, contato, endereço.
- **Um jeito fácil de falar contigo**, como o botão do WhatsApp ou o telefone.
- **Um campo de busca**, se o site tiver muitas páginas.

E um detalhe técnico que teu desenvolvedor precisa garantir: mesmo sendo bonita, essa página tem que responder com o código 404. Se ela responder como "página normal", o Google pode ver dezenas de endereços inexistentes como se fossem conteúdo de verdade.

## Por onde começar

Uma rotina simples, uma vez por mês:

1. Abre o relatório de indexação de páginas no Search Console e olha a lista de "Não encontrada (404)". O post [Página não aparece no Google?](/blog/pagina-nao-indexada/) explica esse relatório.
2. Separa o que é página que mudou de endereço (redireciona), o que é página enviada no sitemap (corrige ou tira do sitemap) e o que é lixo (ignora).
3. Testa os botões e links principais do teu site, principalmente os de contato e agendamento.
4. Confere os links que tu espalhou fora do site: Perfil da Empresa no Google, bio do Instagram, assinatura de e-mail, materiais impressos com QR code.
5. Quando for apagar ou mudar uma página, decide na hora se ela precisa de redirecionamento. Prevenir dá menos trabalho que caçar erro depois.

Se tu está prestes a trocar o site inteiro, esse cuidado vira um projeto maior. Falamos disso no post [Trocar de site sem perder posição no Google](/blog/migracao-de-site-sem-perder-posicao/).

## Resumindo

Erro 404 não é sentença de morte no Google. Ele vira problema quando bloqueia o caminho de alguém que queria te contratar: página que mudou sem redirecionamento, botão quebrado, link importante apontando pro vazio. O resto pode ser ignorado sem culpa.

Quer saber quantos links quebrados o teu site tem hoje? A Bombalo faz essa [análise grátis](/#analise) e te devolve um diagnóstico em até 24 horas.

## Fontes

- [Search Console Help: erros de rastreamento e 404](https://support.google.com/webmasters/answer/2445990?hl=en)
- [Google Search Central: como códigos de status HTTP e erros de rede afetam a Pesquisa](https://developers.google.com/search/docs/crawling-indexing/http-network-errors)
- [Google Search Central: mudar de site com alteração de URLs](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)
