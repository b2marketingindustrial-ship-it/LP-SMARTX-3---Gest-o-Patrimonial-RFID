# LP 3 — Gestão Patrimonial RFID · Smartx

Landing page de **etiquetas e tags RFID para patrimônio** da Smartx.
Destino da campanha de Google Ads **01 "Gestão Patrimonial RFID"**, grupo **Gestão de Ativos e Etiquetas RFID** (SP, MG, SC e PR; atendimento em todo o Brasil).
Palavra-chave principal: **tag rfid para patrimônio** (está no H1 e no título da aba).

URL final: `https://lp.smartx.com.br/etiquetas-rfid` (canonical, sitemap e robots já apontam para ela; o `vercel.json` serve a página nesse caminho e na raiz).

## Estrutura

`index.html`: página única e autocontida (HTML, CSS e JS inline), mesma base visual e de código da LP 4. Sem dependência externa: a fonte Plus Jakarta Sans vai em `assets/fonts/`. Sem menu de navegação, sem botão de WhatsApp e sem formulário próprio.

Seções: topo (H1 + selos; foto de tag aplicada com ondas RFID; atalhos para as 3 linhas) · números e logos de clientes (carrossel) · linhas de produto (3) · tabela técnica (10 modelos, com filtro por superfície e "Cotar" por modelo) · frase de autoridade + 4 dores do inventário patrimonial · aplicações (4) + vídeo de inventário patrimonial · etapas do atendimento (4) + dados que o cliente pode enviar (6) + vídeo "como funciona" · diferenciais (5) · perguntas frequentes (9, com FAQPage no JSON-LD) · faixa de CTA · cotação.



## Desempenho (17/12/2026)

- Fonte **Plus Jakarta Sans** servida com a página (`assets/fonts/`, variável 400–800, latin e latin-ext; licença OFL), com `preload` e `@font-face` no início do `<style>`. Antes vinha do Google Fonts e bloqueava a renderização (~0,8 s).
- O topo não usa mais a animação de entrada: o H1 é o LCP e só aparecia depois do JavaScript. No Lighthouse mobile local (LP 3), FCP foi de 3,0 s para 1,3 s e LCP de 3,1 s para 2,0 s.
- Logo do header em `logo-smartx-preto-400.webp` (400×64); o original de 744px segue no JSON-LD.
- No WordPress (`lps.187-127-0-159.sslip.io`) o desempenho fica no vermelho por causa do servidor e dos plugins, não da página: Apache sem gzip/brotli e em HTTP/1.1, jQuery e `b2-suite/chat.js` no `<head>` sem `defer`, e GTM + 2 gtag + pixel da Meta carregados de imediato.

## Clientes em destaque e FAQ (revisão de 17/12/2026, LPs 2, 3, 4 e 5)

- **Riachuelo, Renner e Havan** ficam numa fileira fixa de 3 cartões maiores (`.logos-featured`), logo abaixo de "Empresas que confiam na Smartx" e antes do carrossel, que segue com os demais logos. Os 3 logos foram copiados da LP 2 (antes esta LP tinha só os 10 de perfil industrial). A altura de cada logo é ajustada por `--h` no próprio `<img>` para os três terem o mesmo peso visual. No celular, os 3 cartões ficam um embaixo do outro. CSS no bloco "Clientes em destaque" no fim do `<style>`.
- **"O que é RFID?"** é a primeira pergunta do FAQ, também no FAQPage do JSON-LD.

## Oferta (10 modelos em 3 linhas)

| Linha | Superfície | Modelos | Foto da linha |
|---|---|---|---|
| Tags Off Metal | Não metálica | SMTX4818 | `assets/etiquetas/smtx4818.webp` |
| Tags On e Off Metal | Metálica e não metálica | SMTX5515 · SMTX9522 · SMTX10534 | `smtx5515.webp` |
| Tags On Metal | Metálica | SMTX10607 · SMTX3612 · SMTX4405 · SMTX4615 · SMTX8520 · SMTX6818 | `smtx6818.webp` |

Dados conferidos no catálogo do site (`/produtos/tags-smartx`): a SMTX5515 é "superfícies metálicas e não metálicas" e as medidas 106x07 e 44x05 estão como no briefing. Todas impressas, serializadas, resistentes a produtos de limpeza; UHF passivas.

Fotos dos 10 modelos tiradas do site smartx.com.br e recortadas em 4:3 em volta da etiqueta (`smtxNNNN.webp` 800×600 nos cards; `smtxNNNN-400.webp` 400×300 na tabela e no topo).

## Padrão B2 (igual nas 5 LPs da Smartx)

- **Header** no modelo da Safemine: barra branca fixa, filete âmbar→grafite no topo, logo preto, frase central com selo (some abaixo de 1024px) e CTA retangular "Solicite sua cotação" ("Cotação" no celular). Sombra só depois de rolar. Sem menu.
- **Largura do conteúdo**: 1320px, com margens de 24px no celular e 40px no desktop (`--page` e `--gutter` no fim do CSS). Header, seções e rodapé usam a mesma largura.
- **CTAs** iguais nas 5: cantos de 12px, âmbar `#f5a40c` com texto grafite, ícone de 18px. Tamanhos: hero 56px (fonte 16px) · seções 52px (15px) · cards 44px (14px, branco com borda) · linha de tabela 36px (13px). Faixa âmbar usa o botão grafite. Bloco "CTAs" no fim do CSS (`--cta-*`).
- **Tipografia** igual nas 5: Plus Jakarta Sans; H1 56px · H2 44px · H3 de card 20px, de linha de produto 25px, de painel 32px · texto 16px · texto de apoio 17px · eyebrow 12px (15px no hero). Bloco "Tipografia" no fim do CSS.
- **Logo** do header leva a https://www.smartx.com.br/ (nova aba).
- **Rodapé** em uma linha a partir de 1300px (entre 1024 e 1299px quebra centralizado): © ano automático + link smartx.com.br · endereço · telefone (11) 5034-8111 e e-mail smartx@smartx.com.br (os do site, página Contato) · política de privacidade · "Desenvolvido por B2 Marketing Industrial".
- **CNPJ pendente**: não está no site da Smartx; entra no primeiro item do rodapé quando o cliente enviar.

## Direção visual (revisão de 30/11/2026, igual nas 5 LPs)

- **Hero** de ponta a ponta, colado no header, cantos arredondados só embaixo; 3 colunas (texto · visual · chat de 300px) com o texto mais largo; cabe na dobra de 900px.
- **Seções** em faixas retas (sem cartão), respiro de 96px (64px no celular), fundo alternado branco/cinza `#f5f5f3` entre as claras; cabeçalhos à esquerda.
- **Ordem** "produto primeiro": prova → linhas → tabela → dor → aplicações → como funciona → segmentos → diferenciais → faixa âmbar → FAQ → cotação.
- **Prova**: números soltos com divisórias + logos em cartões num carrossel. **Diferenciais**: título, texto e CTA à esquerda; cartão escuro "Fabricação própria" + 2×2.
- **Cotação** no padrão B2 4.1.4: fundo cinza, formulário à esquerda, texto + 3 selos à direita (no celular o texto vem antes).
- Ícones (44px, grafite com ícone âmbar), FAQ (860px, "+"/"−") e cartões claros (canto 16px) iguais nas 5.
- O bloco "DIREÇÃO VISUAL" fica no fim do CSS.

## Conversão (2 shortcodes + CTAs do plugin)

- **Chat**: coluna de 300px no hero, `<div id="shortcode-chat">[atendimento_chat id="default"]</div>`.
- **Formulário**: seção de cotação, `<div id="shortcode-cotacao">[atendimento_form id="default-form"]</div>`.
- Os dois espaços não têm caixa, título nem placeholder: só o shortcode, que o WordPress renderiza ao publicar.
- Todo CTA de conversão é `<button type="button" class="btn-slave-whats">`: o plugin de atendimento captura o clique.
- Sem WhatsApp (decisão do cliente) e sem barra fixa de CTA no celular.

## Rastreamento (`data-cta`, para configurar no GTM/GA4)

`header-cta` · `hero-primary` · `hero-secondary` · `hero-linha-off-metal` · `hero-linha-on-off-metal` · `hero-linha-on-metal` · `linhas-off-metal` · `linhas-on-off-metal` · `linhas-on-metal` · `linhas-comparar` (link para a tabela) · `especificacoes-smtx4818` … `especificacoes-smtx6818` (botão "Cotar" de cada um dos 10 modelos) · `especificacoes-cta` · `processo-cta` · `faixa-cta` · `cotacao-cta` (botão "Falar com especialista" da cotação)

## Configuração (bloco `CONFIG` no `<script>` final)

- `gtmId`: ID do Google Tag Manager. Vazio = não carrega.
- `privacyUrl`: política de privacidade (já com a do site).
- Eventos no `dataLayer`: `cta_click` (com `cta_local` = `data-cta` e `produto`) e `faq_open`.

## Números

Na faixa de números estão os de **reserva** do briefing: **2004** (fundação) · **500+** clientes atendidos · **10M+** tags RFID implantadas (rótulo do site, home).
Os únicos números ligados ao patrimônio são os da página "Gestão de Inventário Patrimonial" do site: **95%** de redução no tempo de inventário · **100%** de rastreabilidade dos ativos · **0** perdas por extravio. Eles só foram liberados para a LP 4; se a Smartx liberar para esta, troque os três `.stat` no início da seção "Clientes e números".

## Vídeos

Os dois vídeos do canal da Smartx (`U0YLOtL5uOM` e `QtdIoGKVaWU`) carregam pelo `youtube-nocookie.com` só quando o visitante clica. A capa é desenhada na própria página, de propósito: as capas oficiais do YouTube trazem "Inventário em minutos" e "Garanta 100% de acerto", que estão na lista de claims proibidos do briefing.

## Cores

Tokens **provisórios** (grafite + âmbar do "X" do logo) no `:root`, iguais aos das LPs 1, 2 e 4. Quando a Smartx enviar os hex oficiais, troque só ali.

## Imagens pendentes

| Arquivo | Onde | Situação |
|---|---|---|
| `aplicacao-maquinas.webp`, `aplicacao-ti.webp`, `aplicacao-mobiliario.webp`, `aplicacao-retornaveis.webp` (1200×900) | cards de aplicação | **pendentes**: entram sozinhas quando o arquivo existir em `assets/`; suba as 4 juntas para os cards ficarem iguais |
| `hero-tag-patrimonio.webp` | topo | foto da página patrimonial do site (mão aplicando tag); ver pendência abaixo |

## Pendências

- ID do GTM e hex oficiais de cor. Conferir no WordPress os shortcodes do chat e do formulário (hoje com os ids padrão `default` e `default-form`).
- Domínio: ligar `lp.smartx.com.br/etiquetas-rfid` a este projeto (hoje responde só no endereço `.vercel.app`).
- Fotos de aplicação (4).
- **Confirmar com o cliente:**
  - liberar os números 95% / 100% / 0 para esta LP (ver "Números");
  - a foto do topo mostra uma tag de aço escrita "SMTN5515"; a SMTX5515 do catálogo é branca e flexível. Se a Smartx tiver foto real de tag aplicada num bem, troque o arquivo;
  - o conteúdo dos dois vídeos: as capas trazem claims proibidos, e o vídeo em si pode repetir;
  - as perguntas frequentes (escritas pela B2; "O que é RFID?" entrou como primeira a pedido do cliente). A pergunta sobre localização foi reescrita sem "tempo real", que é claim proibido, e foi incluída "Qual a diferença entre tag On Metal e Off Metal?" para responder às buscas por tipo de superfície;
  - logos: Albert Einstein, PwC e Google (sugeridos no briefing) não estão no site, então ficaram fora da autorização; foram usados 10 logos do site com perfil industrial e corporativo.
- Lacunas do briefing sem resposta na página: "etiquetas rfid para logística" (só embalagens retornáveis), "gestão de inventário" (estoque × patrimônio), prazo de entrega, segurança para TI, argumento de Manutenção. O bloco Segmentos ficou fora (veredicto "insuficiente").
- Quando esta LP entrar no ar, definir o destino de `inventario.smartx.com.br`.

## Deploy

- **Vercel** (projeto `lp-3-gestao-patrimonial-rfid`), conectada a este repositório: todo push na `main` publica em produção.
- **WordPress (branch `wp-build`)**: todo push na `main` roda o workflow `.github/workflows/build-wp.yml`, que executa `scripts/build-wp.py` e publica a saída na branch órfã `wp-build`, lida pelo plugin B2 LP Publisher. A saída tem o `index.html` na raiz, só os arquivos de `assets/` que a página usa, com caminhos absolutos (`/assets/...`), e `robots.txt` e `sitemap.xml`. O script falha se faltar algum arquivo referenciado; as 4 fotos de aplicação (`data-img`) são opcionais e só são listadas como pendentes até existirem.
- Para conferir localmente: `python3 scripts/build-wp.py` gera `dist/` (fora do Git) e lista as fotos pendentes e os arquivos de `assets/` sem uso na página.

Endereço provisório: https://lp-3-gestao-patrimonial-rfid.vercel.app/etiquetas-rfid. A URL final `lp.smartx.com.br/etiquetas-rfid` depende de apontar o domínio da Smartx.
