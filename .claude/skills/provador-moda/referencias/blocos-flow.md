# Blocos de animação para o Flow (FORMATO PRINCIPAL, aprovado)

Este é o formato padrão dos blocos de vídeo. Grok (`blocos-grok.md`) e Muse (`blocos-muse.md`) só quando a pessoa pedir.

Regras do formato (aprovado em teste, não mude a estrutura):
- **Um parágrafo curto de regras + takes numerados por segundo.** Nada de JSON, nada de REGRAS ABSOLUTAS separadas, nada de blocos com título. O Flow entende melhor texto simples.
- Prompt em inglês. Os dois blocos são entregues prontos para colar, cada um num bloco de código.
- **Bloco A:** anexar as imagens 1, 3, 4 e 5. Gancho em 3 takes (rasga, tira e joga o saquinho, abre a peça do tamanho do corpo dela) e depois 4 takes de demonstração alternando cor e plano.
- **Bloco B:** anexar só as imagens 3, 4 e 5. 8 takes de 1 s, sempre trocando a cor e o plano, sem a mesma cor em dois takes seguidos.
- **Todo take começa por um movimento** ("her hands move up…", "she twists…", "she walks…"). Nunca comece um take com pose parada: o Flow congela. Testado: um B que começava com "mãos no quadril" e "começa igual à imagem 5" saiu sem movimento nenhum.
- Todo take cita entre parênteses a imagem, a COR em maiúsculas e o plano (full body / wide, waist shot, close-up).
- Frases fixas: câmera no tripé só com zoom; o queixo na borda de cima; mesma mulher, corpo, quarto e luz; a peça sem mudar; hex de cada cor; "No text, no music, no voice."
- **Para adaptar a outra peça:** troque só o nome da peça, a regra de caimento (ex.: "always outside the shorts, never tucked in, nobody touches the hem" quando a blusa cobre o cós), as cores e os hex, e os detalhes das demonstrações (alça, cava, decote → bolso, fenda, cordão, gola, manga…), usando a biblioteca de demonstrações de `blocos-grok.md`. Mantenha o número de takes, os tempos, a alternância de cor e de plano e as frases fixas.

## Modelo do BLOCO A (anexar imagens 1, 3, 4 e 5)
```
Vertical 9:16 try-on video for Reels. Tripod camera, never moves, never pans; closer shots are only zoom-ins from the same spot. The frame always cuts at her chin: her face never appears, not even in reflections. Same <plus-size> woman, same body, same bedroom and same light as the images. <regra da peça, ex.: Loose dry-fit tank top, always outside the shorts, never tucked in, nobody touches the hem.> Each color exactly as its image: <cor do gancho> #xxxxxx, <cor 2> #xxxxxx, <cor do saquinho> #xxxxxx. Hard cut every 1 to 1.5 seconds, always moving, never still:
0–1s (image 1): she tears open the top of the clear bag with both hands.
1–2s: her right hand pulls out the folded <cor do saquinho> <piece>, her left hand tosses the empty bag onto the <móvel>.
2–3s: she holds the <cor do saquinho> <piece> by <pontos de pegada> and it unfolds, <plus size, as big as her torso / do tamanho do corpo dela>. Quick zoom-in. Hard cut.
3–4.3s (image <n>, <COR>, wide): she takes 2 steps toward the camera, arms swinging; her head leaves the top of the frame, never enters.
4.3–5.5s (image <n>, <COR>, waist shot): <movimento de cintura ou quadril>.
5.5–6.8s (image <n>, <COR>, wide): side step and three-quarter turn, showing <detalhe lateral e costas>.
6.8–8s (image <n>, <COR>, close-up): <dedo ou palma num detalhe>, framed below the chin.
No text, no music, no voice.
```

## Modelo do BLOCO B (anexar só as imagens 3, 4 e 5)
```
Fast-paced vertical 9:16 try-on video for Reels. She is moving in every shot, from the first frame to the last. Tripod camera that never moves or pans; closer shots are only zoom-ins from the same spot. The frame always cuts at her chin: her face never appears, not even in reflections. Same <plus-size> woman, same body, same bedroom and same light as the images. Same <piece> model in all 3 colors, <regra de caimento>. Each color exactly as its image: <cor> #xxxxxx, <cor> #xxxxxx, <cor> #xxxxxx. Hard cut between shots:
0–1s (image <n>, <COR>, full body): her hands move up to her hips over the fabric and she sways her hips side to side in place.
1–2s (image <n>, <COR>, waist shot): she twists her torso from side to side, <a barra ou a saia balançando>.
2–3s (image <n>, <COR>, close-up): her palm slides down <detalhe>.
3–4s (image <n>, <COR>, full body): she turns in place to three-quarters from the back, showing <as costas>, and turns back.
4–5s (image <n>, <COR>, close-up): her fingers trace <gola, decote, cordão, bolso>, framed below the chin.
5–6s (image <n>, <COR>, waist shot): <segundo detalhe: cava, manga, elástico, fenda>.
6–7s (image <n>, <COR>, full body): she walks 2 steps toward the camera, arms swinging; her head stays above the frame.
7–8s (image <n>, <COR>, waist shot): she stops with one hand on her hip and the <fabric / skirt> settles.
No text, no music, no voice.
```

## Exemplo aprovado: regata dry fit plus size (preto, roxo, vermelho)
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
