# Blocos de animação para o Flow (FORMATO PRINCIPAL, aprovado)

Este é o formato padrão dos blocos de vídeo. Grok (`blocos-grok.md`) e Muse (`blocos-muse.md`) só quando a pessoa pedir.

Regras do formato (aprovado em teste, não mude a estrutura):
- **Um parágrafo curto de regras + takes numerados por segundo.** Nada de JSON, nada de REGRAS ABSOLUTAS separadas, nada de blocos com título. O Flow entende melhor texto simples.
- Prompt em inglês. Os dois blocos são entregues prontos para colar, cada um num bloco de código.
- **Bloco A:** anexar as imagens 1, 2, 4 e 5 (veja o PADRÃO ATUAL abaixo: texto curto, takes antes, linha Product no final). Gancho em 3 takes (rasga, tira e joga o saquinho, abre a peça do tamanho do corpo dela) e depois 4 takes de demonstração alternando cor e plano.
- **Bloco B:** anexar só as imagens 3, 4 e 5. 8 takes de 1 s, sempre trocando a cor e o plano, sem a mesma cor em dois takes seguidos (veja o PADRÃO ATUAL do Bloco B abaixo).
- **Abertura fixa dos dois blocos:** "with continuous real-time motion, not a slideshow of still photos. She is moving in every shot, from the first frame to the last." Sem ela, o Flow congelou o gancho (ela só segurava o saquinho) e as poses de mão na cintura e dedo no decote.
- **Ações contínuas:** use "keeps sliding", "keeps gliding", "shifts her weight… as the skirt swings and settles". No gancho, "from the very first frame her hands are already pulling… the plastic visibly rips open". Nunca termine um take numa pose ("she stops…").
- **COLOR LOCK no vídeo:** para a cor que o Flow tende a desviar (vermelhos, terracota, laranja, tons escuros), entra uma frase `<COR> COLOR LOCK` depois dos hex, com a descrição precisa do tom, os desvios proibidos e "same exposure and light as image <n> in every shot, including close-ups". Testado: sem ela, o terracota #c94b36 saiu vermelho #a03731.
- **Todo take começa por um movimento** ("her hands move up…", "she twists…", "she walks…"). Nunca comece um take com pose parada: o Flow congela. Testado: um B que começava com "mãos no quadril" e "começa igual à imagem 5" saiu sem movimento nenhum.
- **Zoom no Bloco B:** é corte seco entre plano aberto e close, não movimento de câmera.
- Todo take cita entre parênteses a imagem, a COR em maiúsculas e o plano (full body / wide, waist shot, close-up).
- Frases fixas: câmera no tripé; rosto sempre fora do quadro; mesma mulher, corpo, quarto e luz; a peça sem mudar; hex de cada cor; "No text, no music, no voice."
- **Cabelo novo e colar chamativo:** os dois blocos levam a frase "She has the same <cabelo novo, ex.: dark brown wavy> hair and wears the same long silver medallion necklace in every shot, over the <piece>." No A, ela vai no FINAL, depois da linha Product; no B, também no FINAL, depois da linha Product. Não descreva mais que isso: as imagens já mostram o cabelo e o colar. Os exemplos abaixo são anteriores a essa regra.
- **Para adaptar a outra peça:** troque só o nome da peça, a regra de caimento (ex.: "always outside the shorts, never tucked in, nobody touches the hem" quando a blusa cobre o cós), as cores e os hex, e os detalhes das demonstrações (alça, cava, decote → bolso, fenda, cordão, gola, manga…), usando a biblioteca de demonstrações de `blocos-grok.md`. Mantenha o número de takes, os tempos, a alternância de cor e de plano e as frases fixas.

## Modelo do BLOCO A (anexar imagens 1, 2, 4 e 5) — PADRÃO ATUAL, aprovado no short estampado
Regras deste bloco (testado, não mude):
- **Anexar 1, 2, 4 e 5.** O Flow aceita só 4 imagens. A Imagem 2 já mostra a peça do saquinho inteira, então ela substitui a imagem vestida dessa cor. O take em que ela veste a cor do saquinho diz "she now wears the <piece> from image 2".
- **Texto curto e nesta ordem:** abertura de movimento → câmera e rosto → takes → linha "Product:" no FINAL. O Flow dá mais peso ao começo do texto. Com a descrição da peça antes dos takes (ou longa demais), a modelo ficou parada. Sem a descrição da peça, a estampa mudou. Com a descrição curta no final, saiu com movimento e com a peça certa.
- **Linha Product:** 1 frase da peça + cada cor em parênteses curtos (base, desenho, detalhe que muda: cinto, botão…) + "never invented, mixed or swapped". Hex só da cor que costuma desviar.
- Peça 2 resultados no Flow: se só um se mexer, é variação do Flow, não do texto.
```
Vertical 9:16 try-on video for Reels with continuous real-time motion, not a slideshow of still photos. She is moving in every shot, from the first frame to the last. Tripod camera, never moves; closer shots are only zoom-ins. The frame always cuts at her chin: her face never appears. Same <plus-size / curvy> woman, same body, bedroom and light as the images. Hard cut every 1 to 1.5 seconds, always moving, never still:
0–1s (image 1): from the very first frame her hands are already ripping open the top of the clear bag.
1–2s: her right hand pulls out the folded <cor do saquinho> <piece>, her left hand tosses the empty bag onto the <móvel>.
2–3s (ends as image 2): she shakes the <cor do saquinho> <piece> open by <pontos de pegada>, <as wide as her hips / as long as her body>. Quick zoom-in. Hard cut.
3–4.3s (image 5, <COR>, wide): she takes 2 steps toward the camera, arms swinging; her head never enters the frame.
4.3–5.5s (image 4, <COR>, waist shot): she sways her hips while her palm keeps sliding along <detalhe da cintura> and back.
5.5–6.8s (<COR DO SAQUINHO>, wide: she now wears the <piece> from image 2): side step and three-quarter turn, showing the hip and the back.
6.8–8s (image 4, <COR>, close-up): her hand keeps <movimento contínuo num detalhe: slipping into the pocket and out again / gliding along the neckline>.
Product: <peça em 1 frase, ex.: high-waisted printed shorts with a wide belt and round buckle, white tank top always tucked in>, same model in every color. Each color exactly as its image, never invented, mixed or swapped: <cor do saquinho> = image 2 (<descrição curta>, <hex da cor difícil>); <cor> = image 4 (<descrição curta>); <cor> = image 5 (<descrição curta>).
She has the same <cabelo novo, ex.: dark brown wavy> hair and wears the same long silver medallion necklace in every shot, over the <piece>.
No text, no music, no voice.
```

Exemplo aprovado (short estampado; saquinho red-rose, imagem 4 blue-leaf, imagem 5 pink-brown):
```
Vertical 9:16 try-on video for Reels with continuous real-time motion, not a slideshow of still photos. She is moving in every shot, from the first frame to the last. Tripod camera, never moves; closer shots are only zoom-ins. The frame always cuts at her chin: her face never appears. Same curvy woman, same body, bedroom and light as the images. Hard cut every 1 to 1.5 seconds, always moving, never still:
0–1s (image 1): from the very first frame her hands are already ripping open the top of the clear bag.
1–2s: her right hand pulls out the folded red-rose shorts, her left hand tosses the empty bag onto the bed.
2–3s (ends as image 2): she shakes the red-rose shorts open by the waistband, as wide as her hips. Quick zoom-in. Hard cut.
3–4.3s (image 5, PINK-BROWN, wide): she takes 2 steps toward the camera, arms swinging; her head never enters the frame.
4.3–5.5s (image 4, BLUE-LEAF, waist shot): she sways her hips while her palm keeps sliding along the belt to the buckle and back.
5.5–6.8s (RED-ROSE, wide: she now wears the shorts from image 2): side step and three-quarter turn, showing the hip and the back.
6.8–8s (image 4, BLUE-LEAF, close-up): her hand keeps slipping into the side pocket and out again.
Product: high-waisted printed shorts with a wide belt and round buckle, white tank top always tucked in, same model in every print. Each print exactly as its image, never invented, mixed or swapped: red-rose = image 2 (cream base, red roses #bb1a14, black leaves, gold chains, black belt); blue-leaf = image 4 (cream base, cobalt-blue leaves, salmon blocks, black belt); pink-brown = image 5 (cream base, magenta flowers, brown patterns, brown belt).
No text, no music, no voice.
```

## Modelo antigo do BLOCO A (anexar 1, 3, 4 e 5) — não use mais; fica só como histórico
```
Vertical 9:16 try-on video for Reels with continuous real-time motion, not a slideshow of still photos. She is moving in every shot, from the first frame to the last. Tripod camera, never moves, never pans; closer shots are only zoom-ins from the same spot. The frame always cuts at her chin: her face never appears, not even in reflections<, ex.: on the glossy wardrobe>. Same <plus-size> woman, same body, same bedroom and same light as the images. <regra da peça, ex.: Fitted sleeveless linen midi sheath dress, same model in every color: round neckline, wide shoulder straps, 4 cm waistband at the waist seam, pencil skirt, one center-front slit, hem at mid-calf; never shorter, no belt, no side slits.> Each color exactly as its image: <cor do gancho> #xxxxxx, <cor 2> #xxxxxx, <cor do saquinho> #xxxxxx. <COR> COLOR LOCK: the <cor> is <descrição precisa, ex.: a burnt clay orange-red with a clearly visible orange undertone>, exactly as in image <n>, hex #xxxxxx; it must never turn <desvios proibidos, ex.: true red, brick red, tomato red, wine or darker>; same exposure and light as image <n> in every shot, in the bag, in her hands and in close-ups. Hard cut every 1 to 1.5 seconds, always moving, never still:
0–1s (image 1): from the very first frame her hands are already pulling the sealed top of the clear bag apart in opposite directions; the plastic visibly rips open.
1–2s: her right hand pulls the folded <cor do saquinho> <piece> out of the bag while her left hand tosses the empty bag onto the <móvel>, where it lands.
2–3s: she grabs the <cor do saquinho> <piece> by <pontos de pegada> and shakes it once; it drops open in front of her body, <plus size, as long as from her shoulders to mid-calf / do tamanho do corpo dela>. Quick zoom-in. Hard cut.
3–4.3s (image <n>, <COR>, wide): she takes 2 steps toward the camera, arms swinging, <detalhe que mexe ao andar>; her head leaves the top of the frame, never enters.
4.3–5.5s (image <n>, <COR>, waist shot): she sways her hips side to side while her palm keeps sliding along <detalhe da cintura> from the center to the side and back.
5.5–6.8s (image <n>, <COR>, wide): side step and three-quarter turn, showing <detalhe lateral e costas>.
6.8–8s (image <n>, <COR>, close-up): her index finger keeps gliding along <gola, decote, alça, cordão>, framed below the chin.
No text, no music, no voice.
```

## Modelo do BLOCO B (anexar só as imagens 3, 4 e 5) — PADRÃO ATUAL, aprovado no short esportivo
Regras deste bloco (tiradas de 2 vídeos de referência da pessoa, não mude):
- **O zoom é corte seco** entre plano aberto e plano fechado, não aproximação da câmera. Alterne aberto e close, com uma cor diferente a cada take.
- **1 movimento simples por take**, em ritmo de caminhada normal. Reprovado em teste: passos rápidos, giro completo e zoom rápido dentro do take (ficou exagerado); e só balançar no lugar (ficou parado).
- **Plano aberto do peito até o calçado; close da cintura até o meio da coxa.** Isso também esconde o rosto no agachamento. Em parte de cima, o close vai do pescoço à cintura.
- **Ordem do texto:** movimento e câmera → takes → Look → Product no FINAL, com o hex de cada cor e o detalhe que só uma delas tem.
- **Movimentos que funcionam:** andar 2 passos, puxar e soltar o cós, passo de lado com a perna esticada, pinçar a barra ou a lateral e soltar, virar de costas, agachamento curto de braços soltos, palma deslizando no tecido, virar de lado e levantar o calcanhar para trás, mãos entrando nos bolsos (se houver). Em saia ou vestido justo, troque o agachamento e a perna esticada por passo de lado e balanço da barra. Se a blusa cobre o cós, nada de mexer no cós.
- **Troque pela peça da vez:** corpo, cômodo, calçado, espelho, cores, hex, detalhes e a linha Product. Mantenha 8 takes de 1 s.

Exemplo aprovado (short esportivo; imagem 3 pink, imagem 4 verde-limão, imagem 5 preto):
```
Vertical 9:16 try-on video for Reels with continuous real-time motion, not a slideshow of still photos. She is moving in every shot, from the first frame to the last, one simple natural movement per shot at normal walking pace; she never runs, jumps or dances. Tripod camera that never moves or pans; the zoom effect comes from hard cuts between wide shots and tight close-ups. Wide shots are framed from her upper chest to her sneakers, close-ups from her waist to mid-thigh: her face never appears, not even in the mirror. Same curvy woman, same body, bedroom and light as the images. Hard cut every second:
0–1s (image 3, HOT PINK, wide): she walks 2 relaxed steps toward the camera, arms swinging naturally, the loose hem moving.
1–2s (image 5, BLACK, close-up): her fingers hold the elastic waistband at both sides, pull it slightly up and outward and release it, the gathers moving.
2–3s (image 4, LIME GREEN, wide): she steps to the side, stretches one leg out, taps the foot on the rug and brings it back, hips following.
3–4s (image 3, HOT PINK, close-up, three-quarter side): her fingers pinch the curved hem next to the side slit, pull it lightly outward and let it fall back.
4–5s (image 5, BLACK, wide): she turns in place from the front to the back, showing the plain back, her arms moving with the turn.
5–6s (image 3, HOT PINK, wide): arms relaxed at her sides, she bends her knees into a short, gentle half squat and rises right back up; the shorts stay in place and covering.
6–7s (image 4, LIME GREEN, close-up): her palm keeps sliding from the waistband down over the hip, showing the soft loose fabric.
7–8s (image 5, BLACK, wide): she turns to her side and lifts one heel back behind her, then lowers it, the shorts swinging softly.
Look: ultra-realistic real smartphone footage, sharp focus, crisp fabric texture, natural skin.
Product: loose high-waisted sports shorts with a gathered elastic waistband, curved hem, small side slits and a small FF logo near the hem on her left leg, white ribbed tank top always tucked in. Each color exactly as its image, never invented, mixed or swapped: hot pink = image 3 (satin sheen, no drawstring, #ec366a, never red or coral); lime green = image 4 (matte, the only one with a front bow, #b3f25b); black = image 5 (satin sheen, no drawstring, #1d1a1d).
No text, no music, no voice.
```

## Modelo antigo do BLOCO B — não use mais; fica só como histórico
```
Fast-paced vertical 9:16 try-on video for Reels with continuous real-time motion, not a slideshow of still photos. She is moving in every shot, from the first frame to the last. Tripod camera that never moves or pans; closer shots are only zoom-ins from the same spot. The frame always cuts at her chin: her face never appears, not even in reflections<, ex.: on the glossy wardrobe>. Same <plus-size> woman, same body, same bedroom and same light as the images. Same <piece> model in all 3 colors, <regra de caimento e detalhes>. She has the same <cabelo novo, ex.: dark brown wavy> hair and wears the same long silver medallion necklace in every shot, over the <piece>. Each color exactly as its image: <cor> #xxxxxx, <cor> #xxxxxx, <cor> #xxxxxx. <COR> COLOR LOCK: the <cor> is <descrição precisa>, exactly as in image <n>, hex #xxxxxx; it must never turn <desvios proibidos>; same exposure and light as image <n> in every shot, including close-ups. Hard cut between shots:
0–1s (image <n>, <COR>, full body): her hands move up to her hips over the fabric and she sways her hips side to side in place.
1–2s (image <n>, <COR>, waist shot): she twists her torso from side to side, <a barra ou a saia acompanhando o quadril>.
2–3s (image <n>, <COR>, close-up): her palm keeps sliding down <detalhe>, showing the fabric texture.
3–4s (image <n>, <COR>, full body): she turns in place to three-quarters from the back, showing <as costas>, and turns back.
4–5s (image <n>, <COR>, close-up): her fingers keep gliding along <gola, decote, cordão, bolso>, framed below the chin.
5–6s (image <n>, <COR>, waist shot): <segundo detalhe em movimento: she lifts her left arm away from her body and her right fingertips trace the armhole…>.
6–7s (image <n>, <COR>, full body): she walks 2 steps toward the camera, arms swinging, <detalhe que mexe ao andar>; her head stays above the frame.
7–8s (image <n>, <COR>, waist shot): she shifts her weight from one hip to the other, her hand landing on her hip as the <fabric / skirt> swings and settles.
No text, no music, no voice.
```

## Exemplo aprovado: vestido tubinho de linho (preto, bege, terracota). Os dois blocos são antigos; use o PADRÃO ATUAL do A e do B
Imagem 3 = terracota, imagem 4 = bege, imagem 5 = preto. Gancho de preto, saquinho com terracota. Aprovado no Flow (Veo, Ingredientes para vídeo): com movimento do começo ao fim e o terracota no tom certo depois do COLOR LOCK.

BLOCO A (antigo, anexava 1, 3, 4 e 5; não use):
```
Vertical 9:16 try-on video for Reels with continuous real-time motion, not a slideshow of still photos. She is moving in every shot, from the first frame to the last. Tripod camera, never moves, never pans; closer shots are only zoom-ins from the same spot. The frame always cuts at her chin: her face never appears, not even in reflections on the glossy wardrobe. Same plus-size woman, same body, same bedroom and same light as the images. Fitted sleeveless linen midi sheath dress, same model in every color: round neckline, wide shoulder straps, 4 cm waistband at the waist seam, pencil skirt, one center-front slit, hem at mid-calf; never shorter, no belt, no side slits. Each color exactly as its image: black #2a2825, beige #d0c3b3, terracotta #c94b36. TERRACOTTA COLOR LOCK: the terracotta is a burnt clay orange-red with a clearly visible orange undertone, exactly as in image 3, hex #c94b36; it must never turn true red, brick red, tomato red, wine or darker; same exposure and light as image 3 in every shot, in the bag, in her hands and in close-ups. Hard cut every 1 to 1.5 seconds, always moving, never still:
0–1s (image 1): from the very first frame her hands are already pulling the sealed top of the clear bag apart in opposite directions; the plastic visibly rips open.
1–2s: her right hand pulls the folded terracotta dress out of the bag while her left hand tosses the empty bag onto the bed, where it lands.
2–3s: she grabs the terracotta dress by the shoulder straps and shakes it once; it drops open in front of her body, plus size, as long as from her shoulders to mid-calf. Quick zoom-in. Hard cut.
3–4.3s (image 5, BLACK, wide): she takes 2 steps toward the camera, arms swinging, the front slit opening at each step; her head leaves the top of the frame, never enters.
4.3–5.5s (image 4, BEIGE, waist shot): she sways her hips side to side while her palm keeps sliding along the waistband from the center to the side and back.
5.5–6.8s (image 3, TERRACOTTA, wide): side step and three-quarter turn, showing the fitted pencil silhouette and the plain back.
6.8–8s (image 4, BEIGE, close-up): her index finger keeps gliding along the round neckline from the center up to the wide shoulder strap, framed below the chin.
No text, no music, no voice.
```

BLOCO B:
```
Fast-paced vertical 9:16 try-on video for Reels with continuous real-time motion, not a slideshow of still photos. She is moving in every shot, from the first frame to the last. Tripod camera that never moves or pans; closer shots are only zoom-ins from the same spot. The frame always cuts at her chin: her face never appears, not even in reflections on the glossy wardrobe. Same plus-size woman, same body, same bedroom and same light as the images. Same fitted sleeveless linen midi sheath dress in all 3 colors: round neckline, wide shoulder straps, 4 cm waistband at the waist seam, pencil skirt, one center-front slit, hem at mid-calf; never shorter, no belt, no side slits. Each color exactly as its image: terracotta #c94b36, black #2a2825, beige #d0c3b3. TERRACOTTA COLOR LOCK: the terracotta is a burnt clay orange-red with a clearly visible orange undertone, exactly as in image 3, hex #c94b36; it must never turn true red, brick red, tomato red, wine or darker; same exposure and light as image 3 in every shot, including close-ups. Hard cut between shots:
0–1s (image 3, TERRACOTTA, full body): her hands move up to her hips over the fabric and she sways her hips side to side in place.
1–2s (image 5, BLACK, waist shot): she twists her torso from side to side, the fitted skirt following her hips.
2–3s (image 4, BEIGE, close-up): her palm keeps sliding down the front of the skirt to the top of the slit, showing the linen texture.
3–4s (image 3, TERRACOTTA, full body): she turns in place to three-quarters from the back, showing the plain back, and turns back.
4–5s (image 5, BLACK, close-up): her fingers keep gliding along the round neckline from one shoulder strap to the other, framed below the chin.
5–6s (image 4, BEIGE, waist shot): she lifts her left arm away from her body and her right fingertips trace the armhole and the wide strap.
6–7s (image 3, TERRACOTTA, full body): she walks 2 steps toward the camera, arms swinging, the front slit opening; her head stays above the frame.
7–8s (image 5, BLACK, waist shot): she shifts her weight from one hip to the other, her hand landing on her hip as the skirt swings and settles.
No text, no music, no voice.
```

## Exemplo anterior: regata dry fit plus size (preto, roxo, vermelho)
Versão antiga, sem a frase de movimento contínuo e sem o COLOR LOCK do vídeo. Serve só de referência para regata; o modelo atual é o do vestido tubinho acima.
Imagem 3 = roxo, imagem 4 = preto, imagem 5 = vermelho. Gancho de preto, saquinho com vermelho.

BLOCO A:
```
Vertical 9:16 try-on video for Reels. Tripod camera, never moves, never pans; closer shots are only zoom-ins from the same spot. The frame always cuts at her chin: her face never appears, not even in reflections. Same plus-size woman, same body, same bedroom and same light as the images. Loose dry-fit tank top, always outside the shorts, never tucked in, nobody touches the hem. Each color exactly as its image: black #151618, purple #753c98, red #e10e10. Hard cut every 1 to 1.5 seconds, always moving, never still:
0–1s (image 1): she tears open the top of the clear bag with both hands.
1–2s: her right hand pulls out the folded red tank top, her left hand tosses the empty bag onto the bed.
2–3s: she holds the red tank top by the straps at her shoulders and it unfolds, plus size, as big as her torso. Quick zoom-in. Hard cut.
3–4.3s (image 4, BLACK, wide): she takes 2 steps toward the camera, arms swinging; her head leaves the top of the frame, never enters.
4.3–5.5s (image 3, PURPLE, waist shot): she sways her hips side to side, the loose hem moving.
5.5–6.8s (image 5, RED, wide): side step and three-quarter turn, showing the armhole and the plain back.
6.8–8s (image 3, PURPLE, close-up): her index finger slides down the strap to the neckline, framed below the chin.
No text, no music, no voice.
```

BLOCO B:
```
Fast-paced vertical 9:16 try-on video for Reels. She is moving in every shot, from the first frame to the last. Tripod camera that never moves or pans; closer shots are only zoom-ins from the same spot. The frame always cuts at her chin: her face never appears, not even in reflections. Same plus-size woman, same body, same bedroom and same light as the images. Same tank top model in all 3 colors, loose, always outside the shorts, never tucked in, nobody touches the hem. Each color exactly as its image: red #e10e10, purple #753c98, black #151618. Hard cut between shots:
0–1s (image 5, RED, full body): her hands move up to her hips over the fabric and she sways her hips side to side in place.
1–2s (image 3, PURPLE, waist shot): she twists her torso from side to side, the loose hem swinging.
2–3s (image 4, BLACK, close-up): her palm slides down the side of the tank top from the armhole to the waist.
3–4s (image 5, RED, full body): she turns in place to three-quarters from the back, showing the plain back, and turns back.
4–5s (image 3, PURPLE, close-up): her fingers trace the round neckline from one strap to the other, framed below the chin.
5–6s (image 4, BLACK, waist shot): she lifts her left arm away from her body and her right fingertips trace the armhole binding.
6–7s (image 3, PURPLE, full body): she walks 2 steps toward the camera, arms swinging; her head stays above the frame.
7–8s (image 5, RED, waist shot): she stops with one hand on her hip and the loose fabric settles.
No text, no music, no voice.
```
