---
title: "Medir resultado do site com GA4: cliques no WhatsApp e formulários"
description: Visita não paga conta, contato sim. Aprende a medir no GA4 os cliques no WhatsApp e os formulários enviados, e o que olhar todo mês.
date: 2026-12-28
category: SEO
image: medir-resultado-com-ga4.jpg
image_alt: Medir cliques no WhatsApp e formulários com GA4
---

"Meu site teve 2 mil visitas este mês." Legal. E quantas viraram conversa no WhatsApp? Se tu não sabe responder, tu está medindo vaidade. Visita é bom, mas o que paga as contas de um consultório ou de um escritório é o contato.

O Google Analytics 4, o GA4, é gratuito e consegue mostrar exatamente isso. Só que ele não vem configurado para o teu negócio. Este post mostra o mínimo que tu precisa ajustar e o que vale olhar todo mês.

## O que é o GA4, em uma frase

É a ferramenta do Google que registra o que acontece no teu site: quem chegou, de onde veio, o que fez lá dentro. Cada ação registrada se chama **evento**. Abrir uma página é um evento. Clicar num link é outro. Enviar um formulário, outro.

O pulo do gato é dizer para o GA4 quais eventos importam para o teu negócio.

## Eventos principais: o nome novo das conversões

Se tu já ouviu falar em "conversão" no Analytics, fica sabendo que hoje o GA4 chama isso de **evento principal** (em inglês, *key event*; muita gente traduz como "evento-chave"). A ajuda do Google explica que evento principal é um evento que mede uma ação particularmente importante para o sucesso do teu negócio. O termo "conversão" ficou reservado para a medição ligada ao Google Ads.

Para um negócio local, os eventos principais costumam ser poucos:

- Clique no botão do WhatsApp.
- Envio do formulário de contato ou agendamento.
- Clique no telefone (no celular, abre a ligação).
- Clique em "Como chegar", se tu tem atendimento presencial.

Uma propriedade padrão do GA4 aceita até 30 eventos principais. Tu não vai precisar nem de perto disso. Quanto menos, mais claro fica.

## Como medir os cliques no WhatsApp

O botão do WhatsApp do teu site é, no fundo, um link para outro endereço (como `wa.me/55519...`). E o GA4 tem a chamada **Medição otimizada**: quando ligada, ela registra automaticamente os "cliques de saída", um evento chamado `click`, sempre que alguém clica num link que leva para outro site. Junto vai o endereço do link, num campo chamado `link_url`.

Isso significa que o clique no WhatsApp já pode estar sendo registrado, só que misturado com qualquer outro link externo. Para separar:

1. No GA4, vai em **Administrador** e, em "Exibição de dados", entra em **Eventos**.
2. Clica em **+ Criar evento**.
3. Dá um nome claro, tipo `clique_whatsapp`.
4. Nas condições, coloca: `event_name` igual a `click` **e** `link_url` contém `wa.me` (ou o formato que o teu botão usa; confere o endereço do link no teu site).
5. Salva. O Google avisa que leva uma hora ou mais para a modificação começar a valer.
6. Depois que o evento novo aparecer na lista, clica na **estrela** ao lado dele para marcar como evento principal.

Para o clique no telefone, e para botões de WhatsApp de plugins que abrem uma janela em vez de um link comum, o caminho depende de como o botão foi feito. Se o evento não aparecer sozinho, vale pedir para quem fez o site configurar um evento próprio.

## Como medir os formulários

A Medição otimizada também tem as **interações com o formulário**: o evento `form_start` dispara na primeira vez que a pessoa mexe num formulário na sessão, e o `form_submit`, quando ela envia.

Como cada formulário é construído de um jeito, não confia no automático sem testar: envia um formulário de teste e confere no relatório de **Tempo real** se o `form_submit` apareceu. Uma alternativa confiável é ter uma página de "obrigado" depois do envio e medir as visitas a ela. Funcionando, marca como evento principal.

## Dois avisos importantes

- **Não vale para trás.** A ajuda do Google é clara: marcar um evento como principal não muda os dados históricos, e eventos criados ou modificados também não se aplicam ao passado. Quanto antes tu configurar, antes começa a ter número.
- **Paciência com os relatórios.** Os relatórios padrão podem levar até 24 horas para mostrar um evento principal novo. O relatório de Tempo real atualiza em minutos e serve para testar.

## De onde vêm os contatos

Saber quantos contatos vieram é metade da história. A outra metade é de onde eles vieram. O relatório certo é o de **Aquisição de tráfego** (em Relatórios > Aquisição > Aquisição de tráfego). Por padrão, ele agrupa as visitas por canal, como "Pesquisa orgânica", "Direto", "Redes sociais orgânicas", "Redes sociais pagas" e "E-mail".

Com os eventos principais configurados, tu consegue ver, por exemplo, quantos cliques no WhatsApp vieram da busca orgânica do Google e quantos vieram do Instagram. Aí a conversa sobre [investir em SEO ou em anúncio](/blog/seo-ou-google-ads/) deixa de ser achismo.

Imagina um escritório de direito previdenciário em Novo Hamburgo que descobre que quase todos os formulários vêm de duas páginas de serviço que chegam pela busca orgânica, e quase nada vem da página inicial. A decisão de onde caprichar fica óbvia.

## O que olhar todo mês

Não precisa morar dentro do GA4. Uma vez por mês, uns 15 minutos, olhando sempre as mesmas coisas:

1. **Total de eventos principais no mês**, comparado com o mês anterior e com o mesmo mês do ano passado.
2. **Eventos principais por canal**: de onde vêm os contatos.
3. **Páginas de entrada que mais geram contato**: quais páginas trazem gente que acaba falando contigo.
4. **Celular x computador**: se quase tudo vem do celular, é lá que o site precisa estar impecável.
5. **Alguma queda brusca?** Se os cliques no WhatsApp zeraram de um dia pro outro, pode ser botão quebrado, não falta de cliente.

Para saber por quais buscas tu aparece no Google, o lugar é outro: o [relatório de Desempenho do Search Console](/blog/relatorio-de-desempenho-search-console/). Os dois se complementam. E se tu quer entender o tráfego que chega de ferramentas de IA, isso é tema do post "Como saber se teu site aparece nas respostas de IA".

## Uma palavra sobre privacidade

Medir cliques e formulários não exige saber quem é a pessoa, e não deveria. Nunca configura o GA4 para captar nome, telefone, e-mail ou o texto que o paciente ou cliente escreveu no formulário. Isso não serve para a análise e cria um risco que tu não precisa correr.

## Resumindo

GA4 sem eventos principais mostra visita; com eventos principais, mostra contato. Configura os cliques no WhatsApp, no telefone e o envio de formulário, testa no Tempo real e olha os mesmos números todo mês. Em pouco tempo tu sabe quais páginas e canais realmente trazem cliente.

Quer conferir se o teu GA4 está medindo o que importa? Pede a [análise grátis](/#analise): a Bombalo olha a configuração do teu site e te manda o resultado em até 24 horas, sem compromisso.

## Fontes

- [Ajuda do Google Analytics: sobre eventos principais](https://support.google.com/analytics/answer/13128484?hl=en)
- [Ajuda do Google Analytics: medição otimizada](https://support.google.com/analytics/answer/9216061?hl=en)
- [Ajuda do Google Analytics: criar e modificar eventos](https://support.google.com/analytics/answer/10085872?hl=en)
- [Ajuda do Google Analytics: relatório de aquisição de tráfego](https://support.google.com/analytics/answer/12923437?hl=en)
