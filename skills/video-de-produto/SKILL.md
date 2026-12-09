---
name: video-de-produto
description: Faz vídeo de divulgação de produto ou feature (demo, oferta, curto para rede social) sobre a tela real do produto, com HyperFrames. Use quando pedirem "vídeo da feature", "vídeo de lançamento", "demo do produto", "vídeo de oferta" ou "curto para o X/Instagram".
---

# Vídeo de produto

Camada de direção em cima da skill oficial `hyperframes` (HeyGen, Apache-2.0). Ela cuida do render; esta skill diz **que vídeo fazer**.

Pré-requisito, uma vez: `npx skills add heygen-com/hyperframes --all`. Leia a skill `hyperframes` antes de montar qualquer composição e siga o contrato dela.

## 1. Escolha o formato antes de escrever roteiro

- **Oferta** (grátis, desconto, trial): anúncio one-page. Logo grande na abertura, a oferta em tipo gigante, uma seção real da página por batida, prova curta do produto (6 a 8 s), fecho com CTA, URL e logo parados por 3 s ou mais. 25 a 35 s.
- **Feature**: um curto por feature, 10 a 20 s, um plano contínuo mostrando a ação do começo ao resultado.
- **Demo completa**: gravação de tela por ato, com cartão de título entre os atos e zoom nos cliques. 3 a 5 min.

Na dúvida entre história e oferta, é oferta. Não escreva storyline narrativa para vender uma oferta.

## 2. Mostre a tela real

- Nada de wireframe, mockup desenhado ou grafismo abstrato no lugar do produto. O vídeo mostra a página ou a tela de verdade; tipografia animada só liga uma tela real à outra.
- Página web: `npx hyperframes capture <url> --json` e olhe os screenshots antes de decidir qualquer coisa.
- Interação (form, clique, carregamento): grave o fluxo real no navegador e registre o instante e a posição de cada clique num JSON ao lado do clipe. É isso que permite zoom e corte automáticos depois.
- Dado sensível, erro, banner de promoção e conta de teste ficam fora do quadro. Dado simulado é avisado a quem pediu o vídeo.

## 3. Capture com sobra de resolução

- Capture em 2x ou 3x (deviceScaleFactor), PNG ou JPEG 100.
- Regra do teto: nunca amplie o bruto além de 1 pixel do bruto por pixel do vídeo final. Se o zoom pedir mais, reduza o zoom ou regrave mais perto. Borrão quase sempre é isso.
- Para o melhor acabamento, renderize em 4K e reduza para 1080p.

## 4. A música manda no tempo

- Escolha a faixa primeiro. Fonte livre: Openverse (`api.openverse.org/v1/audio/?q=...&license=cc0,by`). CC BY exige crédito no post; guarde autor, link e licença num `CREDITS.txt`.
- Meça BPM e o drop com `npx hyperframes beats`.
- Cada plano dura um número inteiro de batidas. O momento mais forte do vídeo (a oferta, o resultado, o "enviado") cai no drop.
- Faixa com introdução fraca: comece de um trecho mais forte.

## 5. Câmera contínua, não teleporte

- Entre dois focos da mesma tela, a câmera viaja (ease `sine.inOut` ou `power2.inOut`). Corte seco entre focos próximos parece travado.
- Clique cai na batida acelerando ou desacelerando o bruto, não cortando.
- Troca brusca de estado da interface vira fusão curta.
- Troca de assunto sem corte: chicote com desfoque horizontal, ou match (a mesma palavra nas duas telas).
- Um toque de 3D (perspectiva, leve rotação, desfoque de profundidade) dá cara de filme de produto; use em plano aberto, não em texto pequeno.
- Cada vídeo tem coreografia e final próprios. Não repita o mesmo molde em série.

## 6. Revise antes de entregar

1. `npx hyperframes check --json` sem violação.
2. Contact sheet (um quadro a cada 0,25 s) e confira: texto legível, nada cortado, nenhum quadro em branco ou de loading.
3. Título fica no mínimo 2,2 s na tela.
4. Assista com som: os cortes e cliques batem com a música?
5. Entregue o MP4 e diga em uma linha a duração, a faixa usada e o crédito que ela exige.

## Armadilhas

- `scroll-behavior: smooth` na página bagunça a captura: force `auto` antes do print.
- Contador regressivo, carrossel e spinner mudam entre quadros: congele o relógio da página ou tire do quadro.
- Imagem com `loading=lazy` aparece vazia: pré-carregue antes de gravar.
- Mudou um corte, re-renderize o vídeo inteiro; emendar trecho desloca a linha do tempo.
- Render pesado com a máquina ocupada perde quadro: renderize sozinho, com poucos workers.
