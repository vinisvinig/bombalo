---
title: "Página não aparece no Google? Motivos comuns e como resolver"
description: Noindex, rastreada mas não indexada, cópia sem canônica: o que significa cada motivo do relatório de indexação do Search Console e quando agir.
date: 2026-12-19
category: SEO
image: pagina-nao-indexada.jpg
image_alt: Página não aparece no Google, motivos e soluções
---

Tu abre o relatório de indexação do Search Console e leva um susto: "48 páginas não indexadas". Quase metade do site! Antes de entrar em pânico, respira. Boa parte desses avisos é normal, e o próprio Google diz isso. O segredo é separar o que é esperado do que está realmente tirando cliente de ti.

## Onde ver isso

No Search Console, o **Relatório de indexação de páginas** mostra quantas páginas o Google tem no índice e, para as que ficaram de fora, o motivo. Se ainda não configurou a ferramenta, começa por [Google Search Console: os primeiros passos](/blog/google-search-console-primeiros-passos/).

A primeira coisa a saber vem da ajuda oficial: não espere que todos os endereços do teu site sejam indexados. URLs fora do índice podem estar ok, desde que tu confirme que o motivo faz sentido. O que importa é que as páginas importantes estejam lá.

## Os motivos, do mais grave ao mais tranquilo

### URL marcado como "noindex"

A página tem uma instrução dizendo ao Google para não indexá-la. Às vezes é proposital (página de agradecimento, área restrita). Às vezes é acidente: a página foi criada como rascunho, uma extensão de SEO marcou errado ou o site foi publicado com a opção de "não indexar" ainda ligada.

**O que fazer:** se a página deveria aparecer, remove o noindex. Se é uma página de serviço, isso é prioridade máxima.

### URL bloqueado pelo arquivo robots.txt

O robots.txt está impedindo o Google de rastrear a página. Se foi intencional, ok. Se não, remove a regra. O post [Sitemap e robots.txt sem complicação](/blog/sitemap-e-robots-txt/) mostra o erro clássico que bloqueia o site inteiro.

### Erro de servidor (5xx) e Erro de redirecionamento

No primeiro caso, o Google não conseguiu resposta do servidor. Pode ser hospedagem instável ou um firewall bloqueando o robô. No segundo, o redirecionamento está em loop, longo demais ou aponta para um endereço inválido.

**O que fazer:** fala com quem cuida da hospedagem ou do site. Esses dois afetam qualquer visitante, não só o Google.

### Bloqueada devido a solicitação não autorizada (401) ou acesso proibido (403)

A página exige login ou o acesso foi negado. Normal para área do cliente. Se é uma página pública, tem algo errado na configuração.

### Erro soft 404

A página diz "não encontrado" (ou está praticamente vazia), mas o servidor responde como se estivesse tudo certo. O Google percebe a contradição.

**O que fazer:** se a página não existe mais, ela deve retornar um erro 404 de verdade ou redirecionar. Se existe, precisa de conteúdo real.

### Não encontrado (404)

A página não existe. Normal para páginas removidas. Se a página só mudou de endereço, cria um redirecionamento 301 para o endereço novo.

### Rastreada, mas ainda não indexada

O Google visitou a página e decidiu não guardar, pelo menos por enquanto. A ajuda diz que isso é comum.

**O que fazer:** se é uma página importante, inspeciona na Ferramenta de inspeção de URL e pergunta com sinceridade: ela é útil? É diferente das outras páginas? Imagina uma clínica em Gravataí com cinco páginas de serviço com o mesmo texto, trocando só o nome do tratamento. O Google pode não ver motivo para guardar todas. Melhorar o conteúdo costuma resolver mais que pedir indexação de novo.

### Detectada, mas não indexada no momento

O Google sabe que a página existe, mas ainda não visitou, às vezes para não sobrecarregar o site. Em geral, não exige ação. Se a página for importante e continuar assim por muito tempo, garante que ela tenha [links internos](/blog/links-internos/) vindo de outras páginas do site.

### Página com redirecionamento

O endereço redireciona para outro. Quem é indexado é o destino, não a origem. Isso é esperado.

### Página alternativa com tag canônica adequada

A página aponta para outra como versão principal, e o Google respeitou. Comportamento correto, sem ação necessária.

### Cópia sem página canônica selecionada pelo usuário

O Google achou páginas parecidas e escolheu ele mesmo qual é a principal. A ajuda diz que isso não é erro.

### Cópia, o Google e o usuário não escolheram a mesma página canônica

Tu indicou uma versão principal, mas o Google discordou e escolheu outra.

**O que fazer:** compara as duas na inspeção de URL e confirma se a página que tu indicou é mesmo parecida e a melhor versão. Os três motivos de cópia têm explicação completa no post [Conteúdo duplicado e a tag canonical](/blog/conteudo-duplicado-e-canonical/).

## Os avisos

Além dos motivos de exclusão, o relatório pode trazer avisos como **Página indexada, mas bloqueada pelo robots.txt**. Nesse caso, a página entrou no índice mesmo bloqueada, provavelmente porque outros sites linkam para ela. Se tu não quer que ela apareça, a saída é tirar o bloqueio e usar noindex, porque com o bloqueio o Google não consegue ler a instrução.

## Como priorizar

Não precisa zerar o relatório. Faz assim:

1. **Lista tuas páginas importantes**: inicial, serviços, sobre, contato e os melhores posts.
2. **Inspeciona cada uma** na ferramenta de inspeção de URL. Está no Google?
3. **Para as que não estão**, olha o motivo e segue as orientações acima.
4. **Ignora os motivos esperados** em páginas sem importância (redirecionamentos, versões alternativas, páginas de sistema).
5. **Depois de corrigir**, usa o botão **Validar a correção** no relatório.

Sobre a validação, a ajuda do Google diz que ela costuma levar até cerca de duas semanas, às vezes mais, e que não se deve clicar de novo até ela terminar, com sucesso ou falha.

## Resumindo

Página fora do índice nem sempre é problema: o Google não indexa tudo, e muitos motivos são esperados. O que exige ação rápida é noindex ou bloqueio indevido em página importante, erros de servidor e conteúdo raso ou repetido. Foca nas páginas que trazem cliente e deixa o resto em paz.

Se o relatório de indexação do teu site está te tirando o sono, a Bombalo olha na [análise grátis](/#analise) e te diz o que realmente importa, em até 24 horas.

## Fontes

- [Ajuda do Search Console: relatório de indexação de páginas](https://support.google.com/webmasters/answer/7440203?hl=pt-BR)
- [Search Console Help: Page indexing report](https://support.google.com/webmasters/answer/7440203?hl=en)
- [Search Console Help: URL Inspection tool](https://support.google.com/webmasters/answer/9012289?hl=en)
