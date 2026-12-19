---
name: provador-moda
description: Cria o pacote completo de um vídeo de provador de moda feminina para Reels/TikTok, a partir de 5 fotos (modelo, 3 cores da peça e cenário). Entrega 7 prompts de imagem para o Nano Banana (Google Flow), sem rosto e com a peça 100% fiel (4 de gancho só com as mãos, mostrando as peças saindo do saquinho e caindo uma a uma, e 3 de demonstração bem enquadradas no cenário), e 2 blocos JSON de animação para o Grok (A com o gancho das 3 peças caindo uma a uma + demonstrações, B só demonstrações). Use quando a pessoa mandar fotos de roupa, de modelo e de cenário, ou pedir "prompts do provador", "vídeo da peça", "blocos do Grok", "faz esse produto".
---

# Skill: provador-moda

## 1. O que faz

A pessoa manda 5 fotos e você devolve:
1. **7 prompts de imagem** (em inglês) para o Flow, modelo 🍌 Nano Banana, 9:16:
   - Imagens 1 a 4 são o **gancho**, uma para cada momento do movimento: só os antebraços e as mãos entram pela borda esquerda. Na 1 as 3 peças ainda estão dentro do saquinho; na 2 o saquinho já foi tirado e as 3 estão na mão; na 3 a peça da frente já caiu para fora do quadro e sobram 2; na 4 sobra só a de trás.
   - Imagens 5, 6 e 7 são as **demonstrações**: ela veste cada cor, em pé, de frente, sem nada nas mãos, bem enquadrada no cenário.
2. **2 blocos JSON de animação** (em português) para o Grok, de 10 s cada.

**Os prompts de imagem seguem sempre a skill prompt-nano-banana (Nano Banana 3):** câmera primeiro, imagens seguidas como edição da anterior, cada mão com uma função e objetos contados. O bloco de pele do rosto e o olhar para a lente ficam de fora, porque o rosto nunca aparece. **O tecido de cada produto é descrito pelo que se vê na foto ampliada** (tipo de tecido, brilho, peso, caimento, como vinca), e o FABRIC LOCK lista os tecidos parecidos que ele não pode virar.

Você não gera imagem nem vídeo e não escreve narração, porque a pessoa grava a narração por fora. Converse em português simples.

**Antes de escrever, olhe as 3 imagens de referência de enquadramento** em `referencias/enquadramento/` (com a ferramenta de leitura de imagem). Elas foram aprovadas e são o padrão para qualquer produto:
- `demonstracao.webp`: o enquadramento das imagens 5, 6 e 7.
- `gancho-imagem-1-saquinho.webp`: a imagem 1.
- `gancho-imagem-2-pecas.webp`: a imagem 2 (as imagens 3 e 4 seguem o mesmo enquadramento, com 2 peças e depois 1).

## 2. Entrada (ordem fixa das fotos)

| Foto | O que é | Uso |
|---|---|---|
| 1 | Modelo de referência | corpo, pele, cabelo e mãos (o rosto nunca aparece) |
| 2 | Peça na cor A | produto |
| 3 | Peça na cor B | produto |
| 4 | Peça na cor C | produto |
| 5 | Cenário (quarto) | lugar, luz e móveis |

- Se as 3 cores vierem numa foto só (ex.: kit), recorte cada cor dessa foto e siga normalmente, declarando em uma linha.
- Se faltar foto ou a ordem estiver confusa, faça **uma** pergunta curta. Fora isso, não pergunte nada: decida e declare a decisão em uma linha.
- As fotos de produto costumam ser prints de loja, com outra modelo e com a interface do app. O prompt sempre manda copiar **só a peça**.
- Se a modelo da foto 1 estiver vestindo outra roupa (mesmo parecida), o prompt manda ignorar a roupa dela.

## 3. Passo a passo

### Passo 1. Ler a peça
Anote: tipo (vestido, calça, short, conjunto, blusa, macacão), tecido aparente, gola ou decote, manga ou alça, cintura (elástico, cordão, cinto, botões), bolsos, fendas, zíper, botões, babados, estampa, comprimento exato da barra e as 3 cores com nome preciso ("marrom chocolate", "vermelho vivo").

**Tom exato da cor (obrigatório):** meça a cor de cada peça direto na foto de produto, com Python/PIL, tirando a mediana de vários trechos lisos do tecido, longe de sombra e de brilho. Anote o hex de cada cor (ex.: vermelho `#9b0415`) e, com `colorsys`, o matiz, a saturação e a claridade, para descrever o tom em palavras no COLOR LOCK (ex.: verde puxando para o azul, pouco saturado, claridade média). Se a mesma cor aparece em duas fotos com tons diferentes, vale **só a foto de produto daquela cor**.

**Referências limpas de cor e tecido (obrigatório):** com PIL, gere para cada cor:
- `produto-<cor>.png`: a foto de produto recortada só na peça, **sem a interface do app** (faixa de preço, selo "2/9", textos). A faixa rosa e o fundo da loja contaminam a cor.
- `amostra-tecido-<cor>.png`: um recorte liso do tecido (uns 170 × 170 px, longe de sombra forte), ampliado para 1024 × 1024. É a referência mais forte de cor e de tecido para o Nano Banana.
Mande os 6 arquivos para a pessoa (SendUserFile) e diga para anexar esses no Flow, no lugar dos prints da loja. Não faça commit deles.

**Tamanho real da peça (obrigatório):** antes de escrever, analise o tamanho da peça. Veja o título e a grade do anúncio (plus size, G1–G3, tamanho único, infantil), a modelo da foto de produto e as medidas, se houver. Anote a largura da peça aberta e o comprimento, em cm, e quantos palmos isso dá (uma mão adulta tem uns 18 cm do punho à ponta do dedo do meio). Referências: uma blusa ou regata plus size tem uns 60–65 cm de largura no peito, aberta, e uns 70 cm de comprimento, mais de 3 vezes o comprimento da mão; um short plus size tem uns 55–60 cm de cintura aberta. Escreva o **SIZE LOCK** (`referencias/prompts-imagem.md`) em todas as imagens do gancho e use a medida para ajustar a câmera: as peças precisam ficar grandes no quadro e bem maiores que as mãos. Peça plus size nunca pode sair com cara de tamanho P ou infantil.

**Cor no prompt:** descreva a cor de forma positiva e curta (nome, hex e "exactly as the fabric swatch"). Não faça listas longas de cores proibidas: o Nano Banana às vezes puxa justamente as cores citadas.

**Cor ainda diferente depois de gerar:** use o prompt de correção (`referencias/prompts-imagem.md`, CORREÇÃO DE COR), que edita a imagem gerada com a amostra de tecido anexada. Se mesmo assim não bater, peça as imagens geradas e corrija o tom da peça com Python, ajustando só os pixels da peça até a mediana bater com o hex medido.

### Passo 2. Completar o look (só nas demonstrações)
- **Conjunto ou peça inteira** (vestido, macacão): não acrescente roupa.
- **Só parte de cima:** escolha uma parte de baixo neutra que combine com as 3 cores (ex.: calça pantalona preta ou legging preta).
- **Só parte de baixo:** use em cima uma camiseta branca justa de manga curta e decote quadrado, ou uma regata branca canelada justa, como na referência `demonstracao.webp`.
- **Acessórios:** pulseira fina (dourada ou prateada) e, se quiser, relógio. Colar fino só se o decote pedir. Os mesmos acessórios aparecem nos pulsos das imagens do gancho.
- **Calçado:** tênis branco para peça casual; sandália nude de tiras finas para peça social ou elegante.
- **O look complementar é o mesmo nas imagens 5, 6 e 7.**
- Declare em uma linha: `Look: … | Calçado: … | Acessórios: …`

### Passo 3. Distribuir as cores
- **No gancho, as 3 peças ficam uma atrás da outra:** na frente a mais escura ou neutra, no meio a intermediária e atrás a mais viva.
- **A peça de trás é a última que sobra na mão.** Ela é da mesma cor da primeira demonstração do Bloco A, para a passagem ficar natural.
- Imagens 5, 6 e 7: uma cor em cada, **na ordem das fotos de produto** (imagem 5 = cor da foto 2, imagem 6 = cor da foto 3, imagem 7 = cor da foto 4).

### Passo 4. Escrever os 7 prompts de imagem
Use os modelos de `referencias/prompts-imagem.md`.
1. **Gancho, saquinho:** a mão de cima segura as 3 peças abertas pela parte de cima. **As 3 peças estão juntas dentro do saquinho transparente**, cuja borda aberta fica **um pouco abaixo da ponta de cima das peças** (uns 8–10 cm abaixo da mão, 10–15% da altura). A mão de cima pega direto no tecido, nunca no plástico, e o plástico fica bem visível (brilho, vincos, borda). Nunca deixe a borda do saquinho no meio das peças. A mão de baixo puxa o saquinho pela ponta de baixo.
2. **Gancho, peças na mão:** igual à 1, sem o saquinho. A mão de baixo segura a barra da peça da frente. O saquinho vazio fica amassado na cama.
3. **Gancho, 2 peças:** a peça da frente já caiu para fora do quadro (não aparece). A mão de cima segura a do meio e a de trás, com o polegar, e **a mão de baixo continua embaixo, no mesmo lugar**, segurando a barra da peça que agora está na frente.
4. **Gancho, 1 peça:** sobra só a peça de trás, na mão de cima, e a mão de baixo continua no mesmo lugar, segurando a barra dela.

**Só as imagens 1 e 5 nascem do zero. As outras são EDIÇÃO da imagem anterior** (regra de continuação da skill prompt-nano-banana): o prompt começa com `EDIT THE FIRST ATTACHED IMAGE`, a imagem gerada anterior vai anexada em 1º lugar e as fotos de produto depois. Assim a câmera, o fundo, a luz, o tamanho das peças e as cores não mudam de uma imagem para a outra.
- Imagem 2 edita a 1 · imagem 3 edita a 2 · imagem 4 edita a 3 (anexar: imagem anterior, foto cor A, foto cor B, foto cor C).
- Imagens 6 e 7 editam a 5, trocando só a cor da peça (anexar: imagem 5 gerada e a foto de produto da cor nova).
- Diga na entrega, em cada imagem, o que anexar e em que ordem.
- Nos prompts que nascem do zero, o bloco da peça, o FABRIC LOCK e o COLOR LOCK vêm logo depois da câmera, antes do cenário: o Nano Banana obedece mais ao que vem primeiro.
5, 6 e 7. **Vestida em cada cor**, em pé, de frente, braços soltos ao lado do corpo, **nada nas mãos**, com o enquadramento da seção 4.2.

### Passo 5. Escrever os blocos do Grok
Use os modelos de `referencias/blocos-grok.md`. Antes de cada JSON vem sempre o texto **REGRAS ABSOLUTAS**. Escreva tudo por extenso: nunca deixe `<...>` nem "(mesmo texto do BLOCO_A)" na entrega.

**Se a pessoa for animar no Muse** (e não no Grok), use `referencias/blocos-muse.md`: sempre **2 blocos, 2 prompts de animação** em inglês (BLOCO A com as imagens 1 a 7: gancho + demonstrações; BLOCO B com as imagens 5, 6 e 7: só demonstrações). O Muse entende pouco: ações curtas, numeradas por segundo, uma por vez, com a mão ESQUERDA e a DIREITA sempre nomeadas e as peças contadas.

### Passo 6. Conferir (seção 6) e entregar (seção 5)

## 4. Regras que não mudam (aprovadas em teste)

### 4.1 Rosto
- **O rosto nunca aparece:** nem na imagem, nem no vídeo, nem em reflexo de espelho.
- **Gancho (imagens 1 a 4):** a mulher fica fora do quadro, à esquerda. Só os antebraços e as mãos entram pela borda esquerda. Cabeça, ombros e corpo nunca aparecem.
- **Demonstrações (imagens 5 a 7):** a borda de cima do quadro corta no queixo.
- Nunca escreva nome de pessoa no prompt. Use sempre "the woman".

### 4.2 Câmera e enquadramento (padrão para qualquer produto)
Veja as imagens de `referencias/enquadramento/`.
- **Gancho (imagens 1 a 4):** tripé na altura do peito, no mesmo ponto nas 4, bem perto, a cerca de 0,6 m das peças, lente 26 mm, de frente. **As peças são o assunto principal e enchem quase o quadro todo** (uns 95% da largura, de perto do topo até perto da base), e as mãos parecem pequenas perto delas (SIZE LOCK). O quarto é só fundo: aparecem só fatias dele em volta das peças, nunca o quarto inteiro. Descrever o quarto inteiro faz o Nano Banana afastar a câmera e encolher as peças.
- **Demonstrações (imagens 5 a 7): plano fechado de corpo inteiro.** Tripé na altura do quadril, a cerca de 1,6 m dela, lente 26 mm, de frente. A borda de cima corta no queixo, mostrando o decote e o alto do peito; a borda de baixo fica logo abaixo do calçado, com um pouco de chão. **O corpo ocupa cerca de 80% da largura do quadro**, com os braços perto das bordas.
- **Os móveis ficam do tamanho real, ao lado dela e na mesma distância da câmera.** Ela fica em pé encostada na lateral da cama ou do móvel, perto o bastante para tocar. Nas laterais do quadro aparecem só fatias dos móveis: uma fatia do guarda-roupa com os puxadores de um lado e a lateral da cama do outro, com o topo do colchão na altura do quadril dela. Sempre inclua o bloco **REAL-WORLD SCALE** (veja `referencias/prompts-imagem.md`).
- **Nunca** mostre o quarto inteiro encolhido atrás dela. Foi testado: com a câmera longe e o quarto todo no quadro, os móveis ficaram pequenos e ela pareceu gigante. Com a câmera longe demais (3,5 m), ela sumiu no cenário. O plano fechado com os móveis ao lado resolve os dois problemas.

### 4.3 Produto 100% fiel
Em todo prompt entra o bloco **THE PIECE** (THE DRESS, THE SHORTS…), com a peça descrita item por item: tecido, gola, manga, silhueta, bolsos, fendas, barra e a lista do que **não** existe nela (estampa, cinto, botões, zíper…). Logo depois vem o **FABRIC LOCK**: o tecido real, visto de perto na foto de produto (amplie um trecho com PIL), como ele estica e vinca no corpo, e a lista dos tecidos que ele **não** pode virar (jeans, sarja, veludo cotelê, malha, lycra brilhante, neoprene…). Em cada imagem, diga qual foto de referência tem a cor exata e inclua o bloco **COLOR LOCK** com o nome da cor, o hex medido e o que a cor **não** pode virar. No gancho, as 3 peças aparecem juntas: inclua o COLOR LOCK das 3 cores.

### 4.4 Corpo
Preserve o corpo da foto 1 (curvilíneo ou plus size, quando for o caso). Nunca emagreça nem remodele. Use o bloco BODY AND SKIN REALISM nos braços, mãos e pernas, e não no rosto.

### 4.5 Vídeo (Grok)
- **Câmera travada no tripé:** nunca gira, nunca faz pan, nunca anda e nunca mostra partes do cenário fora da imagem. Só faz zoom de aproximação a partir do mesmo ponto.
- **Gancho (combinado com a pessoa, vale para Grok e Muse):** a **mão esquerda (a de cima)** segura as peças o tempo todo. A **mão direita (a de baixo)** puxa o saquinho para baixo até ele sair por baixo do quadro (fica lá embaixo, não volta) e a esquerda dá **uma balançadinha leve** nas peças. **Corte.** A mão direita volta direto para as peças, **pega a peça da frente pela parte de baixo (a barra)**, puxa para baixo e tira do quadro; pega a do meio pela barra e tira do quadro, deixando só a última. **Esse formato foi aprovado no Muse: não mude.** A última que sobra, as duas mãos **arrastam um pouco para a frente**, na direção da câmera, e corta para as demonstrações. Nunca duas peças saem juntas.
- **Gancho de até 5 s** (com 4 s o Muse não completava as ações); o resto do bloco é só demonstração.
- **Cabide só na última peça, e só quando a peça não fica segura na mão** (regata, camisa, blusa de alça fina, peça escorregadia): a peça de trás fica presa num **cabide de pregador** (clip hanger), que a mão esquerda segura pelo gancho; as outras ficam presas pelo dedão na frente e saem quando a direita puxa. Peças que ficam seguras na mão (short, calça, saia) vão sem cabide. Nunca ponha cabide em mais de uma peça, e quando não houver cabide nas imagens escreva "no hanger" no prompt de animação.
- **Sem copy, sem narração, sem voz:** escreva no prompt "silent video: no narration, no voice, no talking, no music".
- **Sem virar de costas quando não houver foto da peça de costas:** só viradinha de lado (perfil ou três quartos de frente) e volta. Passos para a frente podem: o corpo cresce e a cabeça sai por cima do quadro, nunca entra.
- **Depois do gancho, só demonstrações dinâmicas:** corte seco a cada 1 a 1,5 s, sempre trocando a cor e o tipo de plano (aberto, médio na cintura, close de detalhe).
- **Nenhum take parado.** Sempre tem um passo, uma mão ou um tecido em movimento.
- Sem narração, música, texto ou preço.

## 5. Formato da entrega (curto, sem explicação longa)

```
Peça: [tipo, detalhes] | Cores: A #hex, B #hex, C #hex
Look: … | Calçado: … | Acessórios: …
Gancho: frente [cor] · meio [cor] · trás [cor] (a que fica na mão)

No Flow: 🍌 Nano Banana · 9:16 · Gere 1 resultado por prompt, na ordem. Imagens 1 e 5 anexam: 1 modelo, 2 cor A, 3 cor B, 4 cor C, 5 cenário. As outras anexam o que está escrito em cada uma.

## IMAGEM 1: gancho (peças saindo do saquinho)
[prompt]
## IMAGEM 2: gancho (3 peças na mão)
[prompt]
## IMAGEM 3: gancho (2 peças na mão)
[prompt]
## IMAGEM 4: gancho (1 peça na mão)
[prompt]
## IMAGEM 5: [cor]
[prompt]
## IMAGEM 6: [cor]
[prompt]
## IMAGEM 7: [cor]
[prompt]

## BLOCO A (Grok). Anexar: imagens geradas 1 a 7
[REGRAS ABSOLUTAS]
[JSON]

## BLOCO B (Grok). Anexar: só as imagens 5, 6, 7 (nunca o último quadro do A)
[REGRAS ABSOLUTAS]
[JSON]
```

**Todo prompt de imagem vai inteiro, pronto para copiar e colar.** Nunca escreva "é o mesmo prompt da imagem X, troque o trecho…": a pessoa não tem como saber o que trocar. **Quando refizer qualquer parte, mande de novo as 7 imagens inteiras, mesmo as que não mudaram** (a pessoa sentiu falta das imagens da modelo quando só o gancho foi reenviado). Os blocos do Grok vão juntos se algo neles mudou.

Logo abaixo dos títulos dos blocos, uma linha: "Cole as REGRAS ABSOLUTAS e o JSON juntos, no mesmo campo do Grok."

Para economizar crédito: nada de explicar as regras, nada de repetir o que já foi dito. Depois da entrega, só uma linha: "Gere a Imagem 1 primeiro e me avise se o enquadramento ficou bom."

## 6. Autochecagem

- [ ] As fotos foram lidas na ordem: 1 modelo, 2 a 4 cores, 5 cenário?
- [ ] Nas imagens 1 a 4, só os antebraços e as mãos aparecem, entrando pela borda esquerda?
- [ ] No gancho, as 3 peças estão uma atrás da outra, com as bordas levemente desalinhadas, e a de trás é a cor da primeira demonstração do A?
- [ ] O polegar da mão de cima segura as 2 peças de trás e os outros dedos seguram a da frente?
- [ ] Nas imagens 5 a 7, o plano é fechado (corpo com cerca de 80% da largura, queixo cortado em cima, calçado logo acima da borda de baixo), com nada nas mãos?
- [ ] Todo prompt de demonstração tem o bloco REAL-WORLD SCALE, com ela ao lado dos móveis e só fatias deles aparecendo?
- [ ] O look complementar, o calçado e os acessórios são iguais nas imagens 5 a 7, e os acessórios dos pulsos são iguais no gancho?
- [ ] Todo prompt tem FACE OUT OF FRAME?
- [ ] Todo prompt tem COLOR LOCK com o hex medido de cada cor que aparece na imagem (as 3 no gancho)?
- [ ] Todo prompt tem o bloco da peça completo, com a lista do que ela **não** tem?
- [ ] Todo prompt tem FABRIC LOCK, descrito a partir do tecido ampliado na foto de produto, sem textura inventada?
- [ ] Na imagem 1, a borda do saquinho fica um pouco abaixo da ponta de cima das peças, a mão pega direto no tecido e o plástico está bem visível?
- [ ] O tamanho da peça foi analisado (Passo 1) e o SIZE LOCK está nas imagens do gancho, com as peças grandes no quadro?
- [ ] No vídeo, as peças nunca são sacudidas e caem uma por vez?
- [ ] A câmera do vídeo está travada, só com zoom, e não há nenhum take parado?
- [ ] As REGRAS ABSOLUTAS estão antes de cada JSON, com os 3 itens (rosto, produto e cor)?
- [ ] Se a blusa cobre o cós, nenhum take mexe na barra dela (bolso, cintura, pinçada)?
- [ ] O B começa de uma imagem limpa, sem o último quadro do A, e todo take cita o número da imagem da sua cor?
- [ ] As demonstrações usam os detalhes reais desta peça (veja a biblioteca em `referencias/blocos-grok.md`)?
- [ ] Nada de `<...>` nem "(mesmo texto)" na entrega, e cada um dos 7 prompts está inteiro, sem "troque o trecho"?

## 7. Lições dos testes (não repetir)
1. **Tom de cor diferente da foto:** resolvido com o hex medido e o COLOR LOCK (Passo 1 e seção 4.3).
2. **Grok mudou a roupa e mostrou o rosto no A:** as REGRAS ABSOLUTAS não foram coladas junto do JSON. Sempre colar as duas coisas juntas.
3. **Grok mostrou o rosto inteiro e reinventou a roupa no começo do B:** o B partia do último quadro do A. Agora o B começa de uma imagem limpa (veja `referencias/blocos-grok.md`).
4. **Grok mudou o tom da peça no vídeo:** as REGRAS ABSOLUTAS têm o item 3, COR, com o hex de cada cor e a luz e a exposição travadas, inclusive nos closes. Em close de tecido escuro, o Grok tende a clarear.
5. **Grok colocou a blusa para dentro da calça:** quando a parte de cima cobre o cós ou os bolsos, nenhuma demonstração mexe na barra da blusa. As REGRAS dizem "a blusa fica sempre solta por fora".
6. **Grok trocou as partes da peça entre as cores no B:** quando uma cor tem modelo diferente, ela fica fora do B (veja `referencias/blocos-grok.md`). Nas REGRAS, escreva também o comprimento da blusa em relação ao cós e ao laço.
7. **Grok criou tiras soltas nas laterais do quadril:** em peça com laço, faixa ou cordão, conte nas REGRAS quantas pontas existem e de onde saem. Proíba tiras soltas nas laterais. No máximo 1 take mexe no laço.
8. **A modelo ficou gigante e os móveis pequenos:** a câmera estava longe e o quarto inteiro aparecia atrás dela. Agora as demonstrações são em plano fechado, com ela ao lado dos móveis e o bloco REAL-WORLD SCALE (seção 4.2).
9. **O Nano Banana copiou a roupa que a modelo da foto 1 vestia:** quando a foto 1 tem uma peça parecida (ex.: vestido de tela aberta), o prompt diz que ela é outra peça e manda nunca copiá-la. No bloco da peça, diga onde o tecido é fechado e onde é vazado.

10. **O tecido saiu diferente do produto:** o prompt descrevia uma textura que a foto não mostra ("canelado fino" numa bengaline lisa), e não havia trava de tecido. Agora todo prompt tem o FABRIC LOCK, escrito depois de ampliar o tecido na foto de produto.
11. **O saquinho ficou só atrás ou só na metade das peças:** agora o prompt diz que as 3 peças estão juntas e inteiras dentro do saquinho, com a borda um pouco abaixo da ponta de cima delas (lição 18).
12. **O tecido de alfaiataria saiu parecendo jeans:** pespontos marcados, braguilha em J e "topstitched" no prompt puxam para jeans. Em tecido de alfaiataria (bengaline, crepe, alfaiataria), as costuras são "fine tone-on-tone stitching, almost invisible", e o FABRIC LOCK diz que é tecido de calça social e proíbe jeans de qualquer cor, sarja, desbotado, rebite e pesponto grosso ou contrastante.
13. **O Grok inventava a queda das peças:** com só 2 imagens de gancho, ele não sabia como ficava a mão depois de cada peça cair. Agora são 4 imagens de gancho, uma para cada momento (3, 2 e 1 peça).
14. **De uma imagem para a outra, a cor e o tamanho das peças mudavam e a mão de baixo sumia:** cada imagem nascia do zero. Agora só as imagens 1 e 5 nascem do zero; as outras editam a imagem anterior (EDIT THE FIRST ATTACHED IMAGE), e a mão de baixo fica no mesmo lugar, segurando a barra da peça da frente.
15. **A cor saiu com outro tom (ex.: verde amarelado em vez de verde sálvia):** o hex sozinho não basta. No COLOR LOCK, descreva também o matiz em palavras (ex.: "cool blue-green undertone, never yellow-green or olive"), a saturação ("low saturation, muted") e a claridade ("medium lightness"), medidos com `colorsys` no Passo 1.

16. **A cor não batia mesmo com hex e COLOR LOCK:** os prints da loja traziam a faixa rosa de preço e o fundo cinza, e o prompt tinha listas longas de cores proibidas. Agora a skill gera a foto de produto recortada e a amostra de tecido de cada cor, e a cor é descrita de forma positiva, com a amostra como referência principal.

17. **A regata plus size saiu pequena na imagem 1:** o prompt não dizia o tamanho e a câmera estava longe (peças em 70% da largura). Agora o Passo 1 analisa o tamanho da peça, todas as imagens do gancho têm o SIZE LOCK (medida em cm e em comprimentos de mão) e as peças ocupam 85–90% da largura do quadro.
18. **O saquinho ficava no meio das peças:** a borda do saquinho fica um pouco abaixo da ponta de cima das peças (uns 8–10 cm abaixo da mão). A mão de cima pega direto no tecido, nunca no plástico, e o plástico tem que ficar bem visível (brilho, vincos e borda).
19. **Mesmo com o SIZE LOCK, as peças continuaram pequenininhas, com cara de roupa de criança:** a câmera a 0,9 m e a descrição do quarto inteiro faziam o Nano Banana afastar o quadro. Agora a câmera fica a 0,6 m, as peças enchem uns 95% da largura, o quarto aparece só em fatias, e o SIZE LOCK diz que é roupa ADULTA, larga como o tronco de uma mulher e mais larga que um travesseiro, com a medida em palmos. Vale para qualquer produto: roupa sempre de adulto, nunca de criança.

20. **No refazer, faltaram as imagens da modelo:** só as imagens do gancho foram reenviadas. Agora todo refazer manda as 7 imagens inteiras.

21. **No Muse, o gancho não saiu nada parecido com o combinado:** o Muse recebia o bloco do Grok, com várias imagens e cortes num prompt só. Agora há o formato do Muse (`referencias/blocos-muse.md`): sempre 2 blocos (A e B), ações por segundo, cortes nomeados por imagem e mãos nomeadas (esquerda segura, direita puxa o saquinho e tira as peças).

29. **No Muse, a mulher mudou:** a versão curta do Bloco A ficou sem o IDENTITY LOCK. Prompt curto, sim, mas **o IDENTITY LOCK vai sempre**, nos dois blocos: mesma mulher, mesmo corpo, pele, cabelo, acessórios, short e tênis, com "do NOT replace her with another woman".
28. **No Muse, a peça tirada ficava na mão e, nas demonstrações, a regata ficou coladinha:** agora a mão direita puxa a peça e **solta na hora**, e a peça cai no chão, para fora do quadro, e nunca fica na mão. Nas demonstrações, o prompt descreve o caimento da foto ("loose, roomy, flowing, never tight or clinging") em cada corte e proíbe a peça colar no corpo. Vale para qualquer produto: o caimento (solto, justo, evasê) é sempre o da foto de produto.
27. **Prompt do Muse longo demais confundia o vídeo:** com muitos blocos e regras, o Muse misturava tudo. Agora o prompt do Muse é curto e segue a estrutura da skill clonar-video-muse (IMAGE-TO-VIDEO, CAMERA, BACKGROUND, PRODUCT, ACTION, AVOID). O gancho tem 2 s por ação: 0–2 s saquinho, 2–4 s preta, 4–6 s roxa, e depois as demonstrações.
26. **No Muse, um braço grande cruzou as peças e o vídeo pulou para a modelo segurando a vermelha na frente do corpo:** a mão direita "voltando para cima" virou um braço inteiro, e as imagens da modelo vestida puxaram a cena antes da hora. Agora o gancho usa as imagens 2, 3 e 4 como **quadros-chave com tempo marcado** ("at 2.3s the frame looks exactly like IMAGE 3"). A mão direita fica embaixo, perto da borda de baixo, e só alcança a barra. O prompt diz que o enquadramento das imagens 1 a 4 fica até os 5 s e que o corpo dela não aparece antes do corte.
25. **No Muse, depois do saquinho a mão ficou alisando a preta e a roxa nem saiu:** a "balançadinha" e o corte para a imagem 2 no meio do gancho viraram alisar a peça. Agora, no Muse, o gancho é um plano contínuo da imagem 1, sem balançadinha e sem corte: assim que o saquinho sai, a direita já pega a barra da preta e tira do quadro do mesmo jeito que tirou o saquinho, depois a roxa, e sobra a vermelha. O prompt proíbe alisar, passar a mão ou tocar a frente das peças.
24. **Mudar o jeito de tirar as peças estragou a animação:** pegar a ponta de cima ao lado do dedão ficou ruim no Muse. O aprovado é a direita puxar cada peça pela barra, para baixo e para fora do quadro.
23. **O Muse pôs cabide e não completou o gancho em 4 s:** agora o gancho vai até 5 s, o prompt proíbe cabide e diz que o vídeo é sem narração.
22. **Gancho comprido e giro de costas sem foto de costas:** o gancho fica em uns 4 s, o saquinho sai por baixo do quadro e fica lá, e as demonstrações não viram de costas quando não há foto de costas (o gerador inventa as costas).

## 8. Exemplos aprovados

`referencias/enquadramento/`: as 3 imagens de enquadramento aprovadas (short de alfaiataria em preto, bege e verde). São o padrão de câmera de toda entrega.

`referencias/exemplo-vestido-camiseta.md` e `referencias/exemplo-conjunto-pantalona.md`: pacotes aprovados no formato antigo do gancho (ela vestida segurando o saquinho com 1 peça). Use-os como modelo do bloco da peça, das REGRAS e do Bloco B. O gancho e as câmeras das imagens agora seguem esta versão da skill.
