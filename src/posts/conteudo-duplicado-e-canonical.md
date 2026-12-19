---
title: "Conteúdo duplicado e a tag canonical"
description: Site com e sem www, links com parâmetros, textos copiados: como o Google lida com páginas repetidas e como indicar qual é a versão principal.
date: 2026-12-19
category: SEO
image: conteudo-duplicado-e-canonical.jpg
image_alt: Conteúdo duplicado e a tag canonical
---

"Conteúdo duplicado dá penalidade no Google." Tu já deve ter ouvido isso, provavelmente de alguém tentando te vender uma auditoria. A verdade é mais tranquila e mais útil: duplicação, na maioria dos casos, não é castigo. É confusão. E confusão se resolve dizendo ao Google qual versão é a principal.

## O que é conteúdo duplicado

É o mesmo conteúdo, ou quase o mesmo, acessível em mais de um endereço. E quase sempre acontece sem ninguém perceber:

- **Com e sem "www"**: www.clinicaexemplo.com.br e clinicaexemplo.com.br abrindo a mesma página.
- **Http e https**: a versão antiga, sem cadeado, ainda funcionando ao lado da segura.
- **Parâmetros na URL**: links de anúncios ou campanhas que adicionam códigos no fim do endereço, como "?gclid=..." ou "?utm_source=instagram". Para o Google, cada variação é um endereço diferente.
- **Barra no final**: /contato e /contato/ às vezes abrem a mesma página.
- **Páginas quase iguais**: cinco páginas de serviço com o mesmo texto trocando só uma palavra.
- **Texto copiado**: conteúdo tirado de outro site, ou o teu texto copiado por outro.

## Duplicação dá penalidade?

Na grande maioria dos casos, não. O guia oficial de SEO do Google diz que ter conteúdo duplicado no site não viola as políticas de spam e não é algo que vá gerar uma ação manual.

O que acontece é outra coisa. Como o Google explica na documentação sobre [como a busca funciona](/blog/como-o-google-rastreia-e-indexa/), ele agrupa páginas iguais ou parecidas e escolhe uma como **canônica**, a versão representativa que pode aparecer nos resultados. As outras ficam em segundo plano.

O problema prático é que o Google pode escolher a versão que tu não queria (aquela com o código de campanha no fim, por exemplo), e os sinais da página ficam espalhados entre vários endereços.

A exceção é a cópia de má-fé. As políticas de spam tratam como problema republicar conteúdo de outros sites sem acrescentar nada original, prática chamada de scraping. Copiar o texto de tratamento do site de outra clínica não é "duplicação inocente". Mais sobre isso em [Práticas que dão penalidade](/blog/praticas-que-dao-penalidade/).

## Como dizer ao Google qual é a versão principal

A documentação do Google lista métodos, do sinal mais forte ao mais fraco.

### 1. Redirecionamento

Quando uma versão não precisa existir, o melhor é redirecionar. O Google diz que o redirecionamento é um sinal forte de que o destino deve ser a versão canônica.

Exemplo clássico: escolher entre com ou sem www e redirecionar a outra versão com um redirecionamento permanente (301). O mesmo para http: tudo deve ir para https.

### 2. Tag canonical

Quando as duas versões precisam continuar existindo (como uma página com parâmetro de campanha), usa a **tag canonical**: uma linha no código da página que aponta qual endereço é o principal. O Google chama de sinal forte.

Imagina um escritório de advocacia em Porto Alegre que divulga a página de direito de família no Instagram com um link cheio de parâmetros de rastreamento. A página com parâmetros deve ter uma canonical apontando para o endereço limpo: /direito-de-familia.

Cuidados que a documentação reforça:

- **Usa endereço completo** na canonical (com https e domínio), não caminho relativo.
- **Não usa o robots.txt** para resolver duplicação.
- **Não usa noindex** para tentar escolher a canônica dentro do mesmo site.

### 3. Sitemap

Colocar só a versão preferida no [sitemap](/blog/sitemap-e-robots-txt/) também ajuda, mas o Google classifica como sinal fraco. Bom complemento, não solução.

### O Google tem a palavra final

Nenhum desses métodos é uma ordem. O Google decide quais páginas são duplicadas com base na semelhança do conteúdo, e pode escolher uma canônica diferente da tua se os sinais forem confusos. Por isso vale manter tudo coerente: o redirecionamento, a canonical, o sitemap e os links internos apontando para a mesma versão.

## Como descobrir se teu site tem duplicação

1. **Testa as variações do teu domínio**: digita com www, sem www, com http e com https. Todas devem terminar no mesmo endereço.
2. **Olha o relatório de indexação de páginas** no Search Console e procura os motivos ligados a duplicação (explicados logo abaixo).
3. **Usa a inspeção de URL** para ver qual canônica o Google escolheu para uma página específica.

Os três motivos do relatório ligados a duplicação:

- **Página alternativa com tag canônica adequada**: está tudo certo, a canonical foi respeitada.
- **Cópia sem página canônica selecionada pelo usuário**: o Google escolheu sozinho. Não é erro, mas vale indicar a principal.
- **Cópia, o Google e o usuário não escolheram a mesma página canônica**: o Google discordou de ti. Merece investigação.

O que fazer com cada motivo do relatório está em [Página não aparece no Google? Motivos comuns e como resolver](/blog/pagina-nao-indexada/).

## E as páginas quase iguais?

Aqui a canonical não é a resposta. Se tu tem cinco páginas de serviço com o mesmo texto, a solução é escrever cada uma de verdade, com informações próprias daquele serviço, ou juntar tudo numa página só, se forem a mesma coisa.

E se o conteúdo for criar páginas por cidade trocando só o nome do município, o risco muda de figura: isso pode cair nas páginas de entrada que as políticas de spam proíbem.

## Checklist

- Uma única versão do domínio (com ou sem www) e as outras redirecionando
- Todo o site em https, com http redirecionando
- Canonical apontando para o endereço limpo nas páginas com parâmetros
- Canonical com endereço completo
- Sitemap só com as versões principais
- Links internos apontando para a versão principal
- Nenhum texto copiado de outro site

## Resumindo

Duplicação comum não dá penalidade: o Google agrupa as versões e escolhe uma. O teu trabalho é ajudar ele a escolher a certa, com redirecionamento quando a cópia não precisa existir e canonical quando precisa. Texto copiado de outros sites é outra história, e aí sim pode virar problema.

Quer saber se teu site tem versões duplicadas confundindo o Google? A Bombalo faz essa verificação na [análise grátis](/#analise) e te responde em até 24 horas.

## Fontes

- [Google Search Central: consolidar URLs duplicados](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls)
- [Google Search Central: guia de SEO para iniciantes](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)
- [Google Search Central: políticas de spam](https://developers.google.com/search/docs/essentials/spam-policies)
- [Ajuda do Search Console: relatório de indexação de páginas](https://support.google.com/webmasters/answer/7440203?hl=pt-BR)
