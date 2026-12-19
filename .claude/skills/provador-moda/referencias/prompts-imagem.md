# Modelos dos 7 prompts de imagem (Nano Banana / Flow)

Antes de escrever, olhe as imagens de `enquadramento/`: elas mostram o resultado esperado de cada prompt.

Cada prompt é **um parágrafo só**, em inglês, montado com os blocos abaixo nesta ordem:
- **Gancho (imagens 1 a 4):** REFS → CAMERA GANCHO → ROOM → HANDS → AÇÃO DO GANCHO → PIECE (uma vez, vale para as 3 cores) → FABRIC LOCK → COLOR LOCK das 3 cores → REALISM + LOCKS.
- **Demonstrações (imagens 5, 6 e 7):** REFS → CAMERA DEMONSTRAÇÃO → REAL-WORLD SCALE → ROOM → WOMAN → (o que ela veste) → PIECE → FABRIC LOCK → COLOR LOCK → POSE → REALISM + LOCKS.

Troque tudo o que está entre `<>`. Repita os blocos inteiros em todos os prompts, porque cada prompt precisa funcionar sozinho.

---

## REFS (sempre primeiro)
```
ATTACHED IMAGES: image 1 is the identity and body reference of the woman (skin tone, body shape, hands, hair). Images 2, 3 and 4 are product references of the same <piece> in <cor A>, <cor B> and <cor C>: copy only the <piece> itself (cut, length, neckline, sleeves, waistband, buttons, pockets, slits, details, fabric and exact color). Ignore everything else in images 2, 3 and 4: the other model's face, hair, body, pose, jewelry, bag, phone and shoes, the studio background, and the phone screen interface, icons, prices and text around the photos. Ignore the clothes worn in image 1<se for parecida: : the <roupa da foto 1> is a different garment, never copy it>. Image 5 is the exact <room>: keep its walls, furniture, curtains, bed, rug, floor and lighting.
```

---

## CAMERA GANCHO (imagens 1 a 4, igual nas 4)
```
CAMERA POSITION: FACELESS HANDS-ONLY HOOK SHOT: phone on a tripod at chest height, about 0.6 m in front of the garments, very close, straight-on, 26mm smartphone main lens. The woman stands just outside the left edge of the frame: only her two forearms and hands enter the frame from the left edge; her face, head, shoulders and body are never in the frame. CLOSE-UP OF BIG ADULT GARMENTS: the garments are the main subject and fill almost the entire frame: from the left edge of the frame almost to the right edge (about 95% of the frame width) and from near the top of the frame down to near the bottom. The hands look small next to them. The room is only a background: just small slices of it show around the garments, never the whole room: <esquerda, ex.: the glossy wardrobe doors with long vertical bar handles on the left>, <centro, ex.: the window with sheer gray curtains in the center>, <direita, ex.: the white nightstand with white flowers and the side of the bed on the right>, <chão, ex.: the gray shaggy rug and glossy floor at the bottom>. Vertical 9:16 smartphone-realistic photo with natural perspective.
```

## HANDS (gancho)
```
HANDS: the forearms and hands of the same woman from image 1: <tom de pele>, real skin with fine knuckle creases, natural short nude manicure; <acessórios, ex.: 1 thin gold chain bracelet on each wrist>. Only her forearms and hands enter the frame, from the left edge: the upper hand at chest height and, when described, the lower hand near the bottom of the frame.
```

## SIZE LOCK (todas as imagens do gancho, logo depois do bloco da peça)
```
SIZE LOCK: this is a full-size ADULT women's <piece>, <PLUS-SIZE / tamanho> (size <grade, ex.: G1 to G3>), made to fit the body of the woman in image 1. Laid open it measures about <L> cm across <ex.: the chest> and about <C> cm long: as wide as an adult woman's torso, wider than a bed pillow, about <n> times the length of the woman's hand. Each <piece> is far wider than the two hands together, about <n2> hand-widths across, and hangs big, wide and generous, filling the frame. The 3 <pieces> are exactly the same big size. Never a small, slim, petite or children's size; never shrink the <pieces> to fit the hands.
```

## AÇÃO DO GANCHO: imagem 1 (peças saindo do saquinho)
```
The upper hand holds the top of 3 <pieces> stacked one behind the other, all open and flat, front facing the lens: the <COR DA FRENTE> <piece> in front, fully visible; the <COR DO MEIO> <piece> right behind it, shifted about 4 cm up and 4 cm to the right; the <COR DE TRÁS> <piece> at the back, shifted another 4 cm up and to the right, so the top edge and the right side of each color show, slightly misaligned. The thumb of the upper hand holds the <COR DO MEIO> and the <COR DE TRÁS> pieces together, and the other fingers hold the <COR DA FRENTE> piece. The fingers of the upper hand grip the bare fabric of the pieces directly, never the plastic. Almost all of the 3 pieces is inside 1 large clear transparent plastic bag: the open top edge of the bag crosses the 3 pieces horizontally just a little below their top edge, about 8–10 cm below the upper hand (about 10–15% of their height from the top), <ex.: just below the waistbands>; above the bag only <o que fica para fora, ex.: the top strip of the 3 pieces with the fingers holding them> sticks out, and everything below, <ex.: from just under the waistband down to the hems>, is inside the bag. Never leave the top edge of the bag in the middle of the pieces. The plastic is clearly visible: a glossy transparent film with bright light reflections, natural creases and a visible rolled top edge, the colors seen clearly through it. The bag is wide enough to hold the 3 stacked pieces together, its sides wrapping around all 3; no piece hangs outside the bag below its top edge. The lower hand pinches the bottom corner of the bag, pulling it down. The plastic has natural creases and soft light reflections. The bag has no label, sticker or print. Exactly 3 pieces, one of each color, nothing else in the bag.
```

## VARIANTE COM CABIDE (só se a peça não fica segura na mão: regata, camisa, alça fina)
Troque a frase da mão de cima nas imagens 1 a 4 por esta:
```
The upper hand holds by its hook 1 plain clip hanger (a simple hanger with 2 small spring clips, like clothespins). Only the <COR DE TRÁS> <piece> at the back hangs on the hanger, its top clipped in the 2 clips. The <COR DA FRENTE> and <COR DO MEIO> <pieces> hang in front of it, their top left corners pinched between the thumb of the upper hand and the hanger, so a pull from below releases them. Exactly 1 hanger.
```

## AÇÃO DO GANCHO: imagem 2 (peças na mão)
```
The upper hand holds the top of 3 <pieces> stacked one behind the other, all open and flat, front facing the lens: the <COR DA FRENTE> <piece> in front, fully visible; the <COR DO MEIO> <piece> right behind it, shifted about 4 cm up and 4 cm to the right; the <COR DE TRÁS> <piece> at the back, shifted another 4 cm up and to the right, so the top edge and the right side of each color show, slightly misaligned. The thumb of the upper hand holds the <COR DO MEIO> and the <COR DE TRÁS> pieces together, and the other fingers hold the <COR DA FRENTE> piece. The lower hand holds the bottom hem corner of the <COR DA FRENTE> piece, keeping it open and flat. There is no bag around the pieces: 1 empty clear plastic bag lies crumpled on the bed on the right side of the frame. Exactly 3 pieces, one of each color.
```

## EDIÇÃO DA IMAGEM ANTERIOR (imagens 2, 3, 4, 6 e 7)
Só as imagens 1 e 5 nascem do zero. As outras começam com este bloco e anexam em 1º lugar a imagem gerada anterior (2 edita a 1, 3 edita a 2, 4 edita a 3, 6 e 7 editam a 5). Depois do bloco vêm: CHANGES (o que muda, com a ação do gancho abaixo ou a troca de cor), STATE OF OBJECTS (quantas peças e onde está o saquinho), PIECE, FABRIC LOCK, COLOR LOCK e os LOCKS do fim.
```
EDIT THE FIRST ATTACHED IMAGE: keep exactly the same camera position, zoom, framing, background, furniture, lighting and color grade, <gancho: the same forearms and hands with the same accessories / demonstração: the same woman with the same body, pose, top, shoes and accessories>, and the same <pieces> with exactly the same size, shape, proportions, position in the frame, fabric and colors. Do not zoom, do not crop, do not move the camera, do not resize, reshape or recolor anything that this description does not change. The other attached images are product references: <lista: the second attached image is the <cor A> <piece>…>; use them only to keep each color and detail exact. Apply only the changes described next.
```
Na troca de cor (imagens 6 e 7): `CHANGES: change only the color of the <piece> to <COR>, exactly as in the second attached image; the <piece> keeps exactly the same cut, size, fit, creases, details and fabric.`

## AÇÃO DO GANCHO: imagem 3 (2 peças na mão)
```
The <COR DA FRENTE> <piece> has already dropped out of the frame and is not visible anywhere. The upper hand now holds only 2 <pieces> stacked one behind the other, open and flat, front facing the lens: the <COR DO MEIO> <piece> in front, fully visible, and the <COR DE TRÁS> <piece> right behind it, shifted about 4 cm up and 4 cm to the right, its top edge and right side showing, slightly misaligned. The thumb of the upper hand holds both pieces together at the top left corner; the other fingers rest open beside them. The lower hand stays exactly where it is in image 6, near the bottom of the frame, now holding the bottom left corner of the hem of the <COR DO MEIO> piece. The empty clear plastic bag lies crumpled on <cama ou móvel>. Exactly 2 pieces in the frame.
```

## AÇÃO DO GANCHO: imagem 4 (1 peça na mão)
```
The <COR DA FRENTE> and <COR DO MEIO> <pieces> have already dropped out of the frame and are not visible anywhere. The upper hand now holds only 1 <COR DE TRÁS> <piece> by the top left corner, between the thumb and the fingers, open and flat, front facing the lens, fully visible: <detalhes principais da peça>. The lower hand stays exactly where it is in image 6, near the bottom of the frame, now holding the bottom left corner of the hem of the <COR DE TRÁS> piece. The empty clear plastic bag lies crumpled on <cama ou móvel>. Exactly 1 piece in the frame.
```

---

## CAMERA DEMONSTRAÇÃO (imagens 5, 6 e 7)
```
CAMERA POSITION: FACELESS CLOSE FULL-LENGTH SHOT: phone on a tripod at the woman's hip height, about 1.6 m in front of her, straight-on, 26mm smartphone main lens; the top edge of the frame cuts just at her chin, so her mouth, nose, eyes and the whole face are outside the frame, and the neckline and the top of her chest are visible; the bottom edge of the frame is just below her <shoes>, which are fully visible with a little floor around them. Her body fills about 80% of the frame width, her arms close to the side edges of the frame. At the sides only narrow slices of the room show: <esquerda, ex.: a slice of the glossy wardrobe with its vertical bar handles on the left>, <direita, ex.: the side of the bed with the white quilted bedspread on the right, and the nightstand behind it>. Vertical 9:16 smartphone-realistic photo with natural perspective, no wide-angle distortion.
```

## REAL-WORLD SCALE (logo depois da câmera, nas demonstrações)
```
REAL-WORLD SCALE: the woman is a normal adult about 1.65 m tall. She stands right beside the <móvel ao lado, ex.: side of the bed>, close enough to touch it, at the same distance from the camera, with <fundo, ex.: the wardrobe> about 50 cm behind her. The furniture keeps its real size next to her: <âncoras, ex.: the top of the mattress reaches her hip, the nightstand top reaches her waist, the wardrobe handles rise from her waist to above her shoulders>. Because the frame is tight, only parts of the furniture are visible. Never show the whole room shrunk behind her, never miniature furniture, never an oversized or giant woman.
```

## ROOM (descreva a foto 5 de forma concreta)
```
The room is the <room> from image 5: <paredes e cor>, <janela e cortinas>, <cama, roupa de cama e estampa>, <guarda-roupa ou outros móveis, com material e puxadores>, <criado-mudo e objetos>, <tapete>, <piso e reflexos>. <luz, ex.: Bright soft natural daylight from the window>, real home atmosphere.
```

## WOMAN (descreva a foto 1, sem rosto)
```
The same woman from image 1: <tipo de corpo, ex.: curvy plus-size body with full bust, soft belly, wide hips and full thighs>, <tom de pele>, <cabelo: cor, comprimento, liso ou ondulado, caindo atrás dos ombros>; <acessórios>; <calçado>.<Se a peça não for inteira: She also wears <peça complementar descrita item por item>.>
```

## PIECE (o bloco que garante a fidelidade)
Na demonstração:
```
She wears the <COR> <piece> (<nome preciso da cor>, exactly as in image <n>). THE <PIECE> (copy exactly from the product images, same model in every color): <tecido e acabamento; onde é fechado e onde é vazado>; <gola ou decote>; <manga ou alça>; <silhueta>; <cintura, botões, passantes>; <bolsos>; <fendas>; <comprimento exato da barra e acabamento>. No <tudo o que a peça NÃO tem: print, belt, drawstring, buttons, zipper, extra seams…>.
```
No gancho, sem "She wears": `THE <PIECE> (the same model in the 3 colors, copy exactly from the product images): …`

## FABRIC LOCK (logo depois do bloco PIECE, em todos os prompts)
Antes de escrever, amplie um trecho da peça na foto de produto (crop com PIL) e descreva o que se vê de verdade: liso ou com textura, fosco ou com brilho, peso, como estica no corpo, que tipo de vinco forma, cor da linha das costuras. Não invente textura que não aparece (ex.: "canelado" num tecido liso vira veludo cotelê na imagem).
```
FABRIC LOCK: the fabric is exactly the one in images 2, 3 and 4: <tecido real, ex.: medium-weight stretch bengaline suiting fabric, smooth and dense, with a soft matte finish and only a very faint soft sheen on the lit areas; no visible weave, no visible ribs, no grain lines>; <estrutura, ex.: tailored and structured, it holds the shape of the piece>. On the body <como se comporta, ex.: it stretches smoothly over the hips and thighs, forming only a few soft, shallow horizontal tension creases at the hips and thighs, exactly as in images 2, 3 and 4>. <costuras, ex.: All seams are neat flat topstitching in thread of the same color>. The fabric must never look like <tecidos proibidos, ex.: denim or jeans, cotton twill with visible diagonal weave, corduroy, ribbed knit, T-shirt jersey, shiny spandex or legging fabric, scuba or neoprene, linen, satin, suede or leather>; never wrinkled, crumpled, fuzzy, pilled, glossy or plastic-looking.
```
Para tecido de alfaiataria (bengaline, crepe, alfaiataria), use costuras "fine tone-on-tone stitching in thread exactly the same color as the fabric, almost invisible" (nunca "topstitched") e acrescente: `It reads as elegant tailored dress-pants fabric, never casual jeans: no contrast or thick stitching, no double jeans-style stitching, no rivets, no metal hardware, no coin pocket, no fading, no whiskering, no wash effects, no denim stiffness, never black or colored denim.`
No gancho, acrescente: `Held in the hand, the fabric hangs flat and smooth with its own structured body, with only soft natural folds, never crumpled.`

## COLOR LOCK (logo depois do FABRIC LOCK; no gancho, um para cada uma das 3 cores)
```
COLOR LOCK: the <COR> fabric must match the exact color of image <n>: <nome preciso da cor>, approximately hex <#xxxxxx>, same hue, same saturation, same darkness. Copy the color from image <n> only; ignore the color of any garment worn in image 1. The room's light must not shift it: no warm or cool tint on the fabric, no color grading, no filter, no brightening, no fading. Natural shading only: folds a little darker, lit areas a little lighter, the base color unchanged. The <COR> must not turn <desvios proibidos>.
```

## POSE (demonstrações, igual nas 3)
```
POSE: she stands straight-on facing the lens, feet about hip-width apart, weight evenly on both legs, arms relaxed and hanging at her sides, hands open and resting lightly next to her thighs, fingers softly curved. Her hands hold nothing.
```

## REALISM + LOCKS (sempre no fim)
Demonstração:
```
BODY AND SKIN REALISM: real unretouched skin on the arms, hands and legs exactly as in image 1: natural uneven skin tone, fine creases at the knuckles and knees, a few tiny moles. Her body keeps the same proportions as image 1, never slimmed or reshaped. No smoothing, no plastic skin, no glow. The woman is the same woman from image 1. Preserve her exact body shape and proportions, skin tone, hair color, hair length and accessories. Photorealistic raw candid iPhone photo, vertical 9:16, slight lens grain, no AI glow. No text. No logos. BODY AND HANDS: realistic human anatomy, the person has exactly two arms and two hands, each hand clearly attached to its own arm and shoulder, natural proportions and finger count. The hands hold nothing. FACE OUT OF FRAME: the face never appears, not in the frame and not as a reflection; any mirror reflects only the room.
```
Gancho:
```
SKIN REALISM: real unretouched skin on the forearms and hands exactly as in image 1: natural uneven skin tone, fine creases at the knuckles, visible tendons and veins, no smoothing, no plastic skin, no glow. Photorealistic raw candid iPhone photo, vertical 9:16, slight lens grain, no AI glow. No text. No logos. HANDS: realistic anatomy, each visible hand with five fingers and attached to its own forearm entering from the left edge of the frame; never an extra hand. The hands hold only the garments and the bag described above, nothing else. FACE AND BODY OUT OF FRAME: no face, head, shoulders or torso in the frame and no reflection of her; any mirror reflects only the room.
```

## CORREÇÃO DE COR (imagem gerada com a cor errada)
Anexar: 1 a imagem gerada · 2 `amostra-tecido-<cor>.png` · 3 `produto-<cor>.png`
```
EDIT THE FIRST ATTACHED IMAGE: keep absolutely everything identical: the same camera, framing, background, lighting, hands, body, pose, clothes, folds, creases, shadows, size and shape of every garment. Recolor only the fabric of the <COR> <piece> (and its fabric-covered buttons) to the exact color of the second attached image, which is a close-up swatch of the real fabric: copy its exact hue, saturation and lightness, <descrição positiva curta, ex.: a medium green with a slight cool blue undertone>, approximately hex <#xxxxxx>. The third attached image shows the same <piece> in this color, for reference only. The fabric keeps the smooth matte surface of the swatch and the same light and shading as the first image: folds slightly darker, lit areas slightly lighter. No other change. No text. No logos.
```
