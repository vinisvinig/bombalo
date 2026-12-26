---
title: "HTTPS: por que o cadeado no navegador importa"
description: Site sem HTTPS aparece como "Não seguro" no navegador e afasta cliente antes do primeiro contato. Entende o que é o certificado e por que o Google se importa.
date: 2026-12-26
category: SEO, Performance
image: https-e-seguranca.jpg
image_alt: HTTPS e o cadeado no navegador
---

Imagina alguém entrando no site da tua clínica para marcar consulta e vendo, ao lado do endereço, um aviso de "Não seguro". Mesmo sem entender o que aquilo significa, a pessoa desconfia. E se o teu site tem formulário pedindo nome, telefone e e-mail, a desconfiança vira desistência. HTTPS é um daqueles itens que ninguém elogia quando está certo, mas todo mundo nota quando está errado.

## O que é HTTPS, sem jargão

Quando alguém acessa teu site, o navegador da pessoa e o servidor onde o site está trocam informações. Com HTTP, essa conversa vai "aberta": alguém no meio do caminho, numa rede Wi-Fi pública por exemplo, pode ler ou até alterar o que está sendo trocado.

Com HTTPS, a conversa é criptografada. Funciona como um envelope lacrado em vez de um cartão-postal. Para isso, o site precisa de um certificado digital (muita gente ainda chama de "certificado SSL").

O endereço muda de "http://" para "https://", e o navegador deixa de mostrar o alerta de conexão não segura.

## O que o navegador mostra quando falta HTTPS

Na central de ajuda do Chrome, o Google explica os avisos que aparecem ao lado do endereço. Quando o site não usa uma conexão particular, o Chrome mostra um ícone com a indicação "Não seguro". A própria ajuda diz que, para resolver, o dono do site precisa proteger o endereço e os dados com HTTPS.

Há ainda um aviso mais grave, quando há algo errado com a privacidade da conexão ou quando o site é marcado como perigoso. Nesses casos, a orientação do Chrome é não inserir informações pessoais.

Para um pequeno negócio, o resultado é simples: aviso de "Não seguro" na tela do cliente é cliente que pensa duas vezes.

## O Google se importa com HTTPS?

Sim. Em 2014, o Google anunciou no blog oficial da Central da Pesquisa que o HTTPS passaria a ser usado como sinal de classificação. Hoje, a documentação sobre experiência na página inclui uma pergunta direta para o dono do site: as páginas são veiculadas com HTTPS? E indica que, se não forem, o site deve ser protegido com esse protocolo.

Mas atenção para não exagerar: HTTPS não faz um site irrelevante aparecer no topo. A mesma documentação diz que o Google sempre busca mostrar o conteúdo mais relevante, mesmo que a experiência na página seja inferior. HTTPS é base, não diferencial mágico. Sem ele, tu perde confiança; com ele, tu só deixa de perder.

## Por que isso importa ainda mais para profissionais intelectuais

Se tu é advogado, médico, psicólogo, nutricionista ou dentista, teu site provavelmente tem formulário de contato ou agendamento. As pessoas podem escrever ali detalhes sensíveis sobre a própria situação. Tráfego sem criptografia nesse cenário é descuido com quem confiou em ti.

Além disso, saúde e direito são temas que o Google cobra mais em confiança. O post [YMYL: por que sites de saúde e direito são cobrados mais](/blog/ymyl-saude-e-direito/) explica. Um aviso de "Não seguro" vai na contramão de tudo o que o teu site tenta transmitir.

## Como verificar se teu site está certo

Testa tu mesmo, em poucos minutos:

1. **Abre o site no navegador** e olha o endereço. Começa com "https://"? Aparece algum aviso ao lado?
2. **Digita o endereço com "http://"** na frente. O site deveria levar automaticamente para a versão "https://". Se continuar em "http://", falta o redirecionamento.
3. **Testa com e sem "www"**. Todas as variações devem levar para uma única versão com HTTPS. O post [Conteúdo duplicado e a tag canonical](/blog/conteudo-duplicado-e-canonical/) explica por que ter versões duplicadas atrapalha.
4. **Navega por várias páginas**, inclusive o formulário. Algum aviso aparece em alguma delas?
5. **Olha o Search Console**: a documentação de experiência na página aponta para um relatório de HTTPS que mostra se tuas páginas estão sendo servidas com segurança.

## Problemas comuns

- **Certificado vencido.** Certificados têm validade. Se ninguém renova, o site passa a exibir aviso de conexão não segura. Confere se a tua hospedagem renova automaticamente.
- **Conteúdo misto.** A página está em HTTPS, mas carrega uma imagem, fonte ou script por "http://". O navegador pode reclamar ou bloquear esse conteúdo.
- **Sem redirecionamento.** O HTTPS existe, mas a versão HTTP continua acessível, gerando duas versões do mesmo site.
- **Links internos antigos.** Menus e textos apontando para "http://", forçando redirecionamentos desnecessários.

## Quanto custa e quem resolve

Muitas hospedagens oferecem certificado sem custo extra e com renovação automática. Antes de pagar por um certificado, pergunta à tua hospedagem o que já está incluído. Para a maioria dos sites de pequenos negócios, um certificado padrão resolve.

Se teu site ainda está em HTTP, a mudança para HTTPS deve ser feita com redirecionamento correto de todas as páginas, para não perder o que já foi conquistado no Google.

## O que é perda de tempo

- **Pagar caro por certificado "premium"** achando que vai ranquear melhor. Para SEO, o que importa é ter HTTPS funcionando.
- **Colocar selo de "site seguro"** em imagem no rodapé. Quem decide se aparece o aviso é o navegador, não o selo.

## Fechando

HTTPS protege a conversa entre teu site e o visitante, evita o aviso de "Não seguro" e faz parte do que o Google considera uma boa experiência na página. Não vai te colocar no topo sozinho, mas a falta dele afasta clientes antes mesmo do primeiro contato.

Não tem certeza se o teu site está com HTTPS em ordem? Pede para a Bombalo conferir na [análise grátis](/#analise), com resposta em até 24 horas.

## Fontes

- [Ajuda do Chrome: verificar se a conexão de um site é segura](https://support.google.com/chrome/answer/95617?hl=pt-BR)
- [Google Search Central: experiência na página](https://developers.google.com/search/docs/appearance/page-experience?hl=pt-br)
- [Google Search Central Blog: HTTPS como sinal de classificação (2014)](https://developers.google.com/search/blog/2014/08/https-as-ranking-signal)
