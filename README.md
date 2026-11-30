# LP 3 — Gestão Patrimonial RFID · Smartx

Landing page de **etiquetas e tags RFID para patrimônio** da Smartx.
Destino da campanha de Google Ads **01 "Gestão Patrimonial RFID"**, grupo **Gestão de Ativos e Etiquetas RFID** (SP, MG, SC e PR; atendimento em todo o Brasil).
Palavra-chave principal: **tag rfid para patrimônio** (está no H1 e no título da aba).

URL final: `https://lp.smartx.com.br/etiquetas-rfid` (canonical, sitemap e robots já apontam para ela; o `vercel.json` serve a página nesse caminho e na raiz).

## Estrutura

`index.html`: página única e autocontida (HTML, CSS e JS inline), mesma base visual e de código da LP 4. Única dependência externa: Google Fonts (Plus Jakarta Sans). Sem menu de navegação, sem botão de WhatsApp e sem formulário próprio.

Seções: topo (H1 + selos; foto de tag aplicada com ondas RFID; atalhos para as 3 linhas) · números e logos de clientes (carrossel) · linhas de produto (3) · tabela técnica (10 modelos, com filtro por superfície e "Cotar" por modelo) · frase de autoridade + 4 dores do inventário patrimonial · aplicações (4) + vídeo de inventário patrimonial · etapas do atendimento (4) + dados que o cliente pode enviar (6) + vídeo "como funciona" · diferenciais (5) · perguntas frequentes (8, com FAQPage no JSON-LD) · faixa de CTA · cotação.

## Oferta (10 modelos em 3 linhas)

| Linha | Superfície | Modelos | Foto da linha |
|---|---|---|---|
| Tags Off Metal | Não metálica | SMTX4818 | `assets/etiquetas/smtx4818.webp` |
| Tags On e Off Metal | Metálica e não metálica | SMTX5515 · SMTX9522 · SMTX10534 | `smtx5515.webp` |
| Tags On Metal | Metálica | SMTX10607 · SMTX3612 · SMTX4405 · SMTX4615 · SMTX8520 · SMTX6818 | `smtx6818.webp` |

Dados conferidos no catálogo do site (`/produtos/tags-smartx`): a SMTX5515 é "superfícies metálicas e não metálicas" e as medidas 106x07 e 44x05 estão como no briefing. Todas impressas, serializadas, resistentes a produtos de limpeza; UHF passivas.

Fotos dos 10 modelos tiradas do site smartx.com.br e recortadas em 4:3 em volta da etiqueta (`smtxNNNN.webp` 800×600 nos cards; `smtxNNNN-400.webp` 400×300 na tabela e no topo).

## Conversão (shortcode do plugin)

Na seção `#cotacao` há um cartão **vazio**, reservado para o formulário: o `<div id="shortcode-cotacao">`. Cole ali o shortcode do plugin (ou o HTML que ele gera). O cartão tem altura mínima de 420–540 px para o layout não pular; se o formulário for mais alto, ele cresce junto.
Dados sugeridos para o formulário (os mesmos do bloco "Dados que você pode enviar"): quantidade de ativos, tipo de bem, superfície, ambiente de uso, base de cadastro e código atual.
UTMs, `gclid` e `keyword` ficam em `localStorage` (`sx_track`) e em `window.SX_TRACKING`, para o plugin preencher campos ocultos.

## Configuração (bloco `CONFIG` no fim do `index.html`)

- `gtmId`: ID do Google Tag Manager. Vazio = não carrega.
- `privacyUrl`: política de privacidade (já com a do site).
- Eventos no `dataLayer`: `cta_click` (com `cta_local` e `produto`), `faq_open`, `filtro_tabela` e `video_play`. UTMs, `gclid` e `keyword` ficam guardados por 90 dias.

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

- Shortcode do plugin, GTM e hex oficiais de cor.
- Domínio: ligar `lp.smartx.com.br/etiquetas-rfid` a este projeto (hoje responde só no endereço `.vercel.app`).
- Fotos de aplicação (4).
- **Confirmar com o cliente:**
  - liberar os números 95% / 100% / 0 para esta LP (ver "Números");
  - a foto do topo mostra uma tag de aço escrita "SMTN5515"; a SMTX5515 do catálogo é branca e flexível. Se a Smartx tiver foto real de tag aplicada num bem, troque o arquivo;
  - o conteúdo dos dois vídeos: as capas trazem claims proibidos, e o vídeo em si pode repetir;
  - as 8 perguntas frequentes (escritas pela B2). A pergunta sobre localização foi reescrita sem "tempo real", que é claim proibido, e foi incluída "Qual a diferença entre tag On Metal e Off Metal?" para responder às buscas por tipo de superfície;
  - logos: Albert Einstein, PwC e Google (sugeridos no briefing) não estão no site, então ficaram fora da autorização; foram usados 10 logos do site com perfil industrial e corporativo.
- Lacunas do briefing sem resposta na página: "etiquetas rfid para logística" (só embalagens retornáveis), "gestão de inventário" (estoque × patrimônio), prazo de entrega, segurança para TI, argumento de Manutenção. O bloco Segmentos ficou fora (veredicto "insuficiente").
- Quando esta LP entrar no ar, definir o destino de `inventario.smartx.com.br`.

## Deploy

Vercel (projeto `lp-3-gestao-patrimonial-rfid`), conectada a este repositório: todo push na `main` publica em produção.
Endereço provisório: https://lp-3-gestao-patrimonial-rfid.vercel.app/etiquetas-rfid. A URL final `lp.smartx.com.br/etiquetas-rfid` depende de apontar o domínio da Smartx.
