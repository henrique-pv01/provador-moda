# Modelos dos 5 prompts de imagem (Nano Banana / Flow)

Cada prompt é **um parágrafo só**, em inglês, montado com os blocos abaixo nesta ordem:
REFS → CAMERA → ROOM → WOMAN → OUTFIT CHANGE → HAIR CHANGE → NECKLACE → (o que ela veste) → PIECE → AÇÃO DAS MÃOS → BODY REALISM → ANCHOR → LOCKS → IMAGE QUALITY.
Troque tudo o que está entre `<>`. Termine sempre com o IMAGE QUALITY. Repita os blocos inteiros em todos os prompts, porque cada prompt precisa funcionar sozinho.

---

## REFS (sempre primeiro)
```
ATTACHED IMAGES: image 1 is the identity and body reference of the woman. Images 2, 3 and 4 are product references of the same <piece> in <cor A>, <cor B> and <cor C>: copy only the <piece> itself (cut, length, neckline, sleeves, waistband, pockets, slits, details, fabric and exact color). Ignore everything else in images 2, 3 and 4: the other model's face, hair, body, pose, jewelry and shoes, the studio background, and the phone screen interface, icons and text around the photos. Image 5 is the exact <room>: keep its walls, window, curtains, furniture, floor and daylight.
```

## CAMERA + POSIÇÃO (as 5 imagens, qualquer cenário)
O bloco abaixo é o plano de corpo inteiro próximo (imagens 2 a 5). Na Imagem 1, aplique também as trocas do plano do gancho, logo depois dele.
Troque só o que está entre `<>`, com os móveis reais da foto do cenário. Se não houver tapete, use o piso livre. Nas REFS, escreva sobre o cenário: "keep the same furniture, positions, colors, floor and light, but reframe it as described below".
```
CAMERA POSITION: FACELESS FULL-LENGTH SHOT: phone on a tripod at adult eye level, straight-on and tilted slightly down, about 2.1 m in front of the woman, close enough that she is clearly the main subject and fills the frame, with the floor only in about the lower third of the frame. HOW TO FRAME THE ROOM: use a slightly tighter framing of the room image that leaves out its upper part. The ceiling, the crown molding, the ceiling lights and the top of <the wardrobe / tallest furniture> are completely outside the frame; behind her upper body there is only <plain wall / curtain>. The wall and <the wardrobe> continue upward beyond the top edge, so the room is clearly much taller than she is. <Móvel da esquerda> on the left and <móvel da direita> on the right look large and close, both cut by the side edges of the frame. HOW THE WOMAN STANDS IN THE ROOM: an adult woman of average height, about 1.65 m tall, standing inside the room between <móvel da esquerda> and <móvel da direita>, centered. Both feet are on <the front part of the rug, close to its front edge>, with <rug> visible around her feet. Her <shoes> sit at about 93% of the frame height from the top; below them the frame shows only <a narrow strip of rug or floor>. The top edge of the frame cuts across her chin, so her mouth, nose, eyes and the whole face are outside the frame; everything from her chin down to her <shoes> is fully visible. Her body including both arms takes up about two thirds of the frame width, with a narrower part of the room visible on both sides of her; both elbows, both hands and everything she holds stay inside the frame. SIZE COMPARED WITH THE FURNITURE: <ex.: the real wardrobe is about 2.4 m tall, far taller than she is, and its long door handle is at the height of her chest and waist; the mattress top reaches about the middle of her thighs>. She must never look as tall as <the wardrobe> or the ceiling, never look like a giant or pasted in the foreground, and her feet must never touch the bottom edge. Natural soft contact shadows under her <shoes>. The size comes only from distance: her body proportions stay exactly the same. Vertical 9:16 smartphone-realistic photo with natural perspective.
```

**Trocas do plano do gancho (só a Imagem 1, ainda mais perto):** se a barra da peça vestida passa do meio da panturrilha, não troque nada e use o plano de corpo inteiro.
- `FACELESS FULL-LENGTH SHOT` → `FACELESS MEDIUM-WIDE HOOK SHOT`
- `about 2.1 m` → `about 1.8 m`, e `with the floor only in about the lower third of the frame` → `with only a little floor visible behind her legs`
- No lugar das frases dos pés, do `<shoes>` a 93% e do "everything from her chin down to her <shoes> is fully visible": `The bottom edge of the frame cuts across her mid-calves, so her feet are outside the frame; everything from her chin down to her mid-calves is fully visible, including the whole hem of the <piece>.`
- `about two thirds of the frame width` → `about three quarters of the frame width`
- Tire `her feet must never touch the bottom edge` e `Natural soft contact shadows under her <shoes>`.
- O teto fora do quadro e a comparação com os móveis continuam iguais.

## ROOM (descreva a foto 5 de forma concreta)
```
She stands in the <room> from image 5, <onde ela está, ex.: in the open floor space between the bed and the wardrobe, with the window behind her>: <paredes e cor>, <janela e o que se vê lá fora>, <cortinas>, <cama, roupa de cama e estampa>, <guarda-roupa ou outros móveis, com material e puxadores>, <piso e reflexos>. <luz, ex.: Bright soft natural daylight from the window>, real home atmosphere.
```

## WOMAN (descreva a foto 1, sem rosto)
```
The same woman from image 1: <tipo de corpo, ex.: curvy plus-size body with full bust, soft belly, wide hips and full thighs>, <tom de pele>, <cabelo NOVO: cor, comprimento e formato, diferentes da foto 1>; <acessórios, ex.: 1 slim silver watch on her left wrist, 1 thin silver chain bracelet on her right wrist>; <calçado, ex.: clean white low-top leather sneakers with white laces>.<Se a peça não for inteira: She also wears <peça complementar descrita peça por peça>.>
```

## OUTFIT CHANGE (logo depois do WOMAN, nas 5 imagens)
Os acessórios e o calçado do bloco WOMAN são os **novos**, nunca os da foto 1 (SKILL.md, Passo 2). Em conjunto ou peça inteira, tire o trecho da peça complementar.
```
OUTFIT CHANGE: image 1 is a reference only for her body, skin and hands. Do not copy the clothes, shoes or accessories she wears in image 1: no <calçado da foto 1>, no <acessórios da foto 1>, no <parte de cima ou de baixo da foto 1>. She wears only the new items described here: <calçado novo>, <acessórios novos>, the statement necklace described below and <peça complementar nova>, together with the <piece>.
```

## HAIR CHANGE (logo depois do OUTFIT CHANGE, nas 5 imagens)
```
HAIR CHANGE: do not copy the hair of image 1: no <cor e formato do cabelo da foto 1>. Her hair is now <cor nova, ex.: dark chocolate brown>, <formato novo, ex.: with soft loose waves>, <comprimento, ex.: falling just below her shoulders>, natural and realistic, with individual strands and natural shine, one even color from the top edge of the frame to the tips, no leftover <cor antiga> strands. It rests behind and at the sides of her shoulders and never covers the neckline, the necklace or the front of the <piece>. Only the hair changes: her body, proportions and skin tone stay exactly as in image 1.
```

## NECKLACE (logo depois do HAIR CHANGE, nas 5 imagens)
Colar padrão: longo, prateado, de medalhões. Se a foto 1 já mostra o colar, escreva "exactly the one she wears in image 1" e não o liste entre os itens proibidos do OUTFIT CHANGE. Se a pessoa mandar a foto do colar separada, anexe-a como image 6 e troque a referência. Sem foto, tire o trecho "exactly the one…" e fique só com a descrição.

**Imagem 1 (completo):**
```
STATEMENT NECKLACE: around her neck she wears 1 bold, eye-catching long necklace, exactly the one she wears in image 1: a thin silver chain falling in two strands from the sides of her neck down to her hips, with flat round brushed-silver medallions of different sizes along it: two small ones near the collarbones, two medium ones on the upper chest, 1 large domed medallion at the center of the chest where the strands meet, and smaller ones spaced below it. It hangs over the outside of the <piece>, on top of the fabric, clearly visible and catching the window light. Only 1 necklace, no other pendant.
```

**Imagens 2 a 5 (manter):**
```
KEEP THE NECKLACE: she is still wearing the same long silver medallion necklace: same thin chain, same round brushed-silver medallions, same large domed medallion at the center of the chest, same length down to her hips, over the outside of the <piece>. Do not remove, shorten, change or duplicate it.
```
- **Colar e detalhes da peça:** nas 5 imagens, acrescente no fim do bloco: `The necklace never covers, touches or merges with the <cordão, botões, laço, cós ou decote da peça>.` Se a peça tem cordão, laço ou cós para mostrar, troque "down to her hips" por "down to her waist" em todos os prompts.
- **Imagem 1:** o saquinho fica na cintura e cobre só a ponta de baixo: `The large medallion stays fully visible above the bag; the lower end of the necklace passes behind the bag.`
- **Imagem 2:** a peça aberta cobre quase todo o colar: `The necklace stays around her neck: the chain is visible at her neck and the rest is hidden behind the <piece> in her hands; it is not attached to that <piece>.`

## PIECE (o bloco que garante a fidelidade)
```
She wears the <COR> <piece> (<nome preciso da cor>, exactly as in image <n>). THE <PIECE> (copy exactly from the product images, same model in every color): <tecido e acabamento>; <gola ou decote>; <manga ou alça>; <silhueta, ex.: straight relaxed column silhouette that skims her body without clinging and without flaring>; <cintura>; <bolsos>; <fendas>; <comprimento exato da barra>. No <tudo o que a peça NÃO tem: print, belt, drawstring, buttons, zipper, extra seams…>.
```

## AÇÃO DAS MÃOS (uma função para cada mão)

**Imagem 1, gancho:**
```
Both hands hold the top edge of 1 clear transparent plastic bag in front of her waist, one hand at each top corner, the heat-sealed top edge still closed, the bag hanging flat and facing the lens. The bag is about 30 cm wide and 35 cm tall, with no label, sticker or print. Inside it there is exactly 1 <COR DO SAQUINHO> <piece> (<cor precisa>, as in image <n>), folded into a neat flat rectangle, its color and texture clearly visible through the plastic, nothing sticking out. The plastic has small natural creases and soft window reflections.
```

**Imagem 2, peça aberta** (com o PIECE SIZE LOCK, obrigatório: sem ele a peça aberta sai pequena demais para o corpo dela):
```
With both hands raised to shoulder height, she holds 1 <COR> <piece> open in front of her body by <pontos de pegada: its two shoulder seams / both sides of the waistband>, one hand at each side; the piece hangs straight down by its own weight, front facing the lens, fully unfolded and flat: <liste todos os detalhes visíveis>. PIECE SIZE LOCK: the <piece> in her hands is the same size as the one she wears, a <plus-size / tamanho dela> garment made for her body: about as wide as her own torso (or hips), and as long as from her shoulders down to <onde a barra cai no corpo>; held at her shoulders, it covers her torso from the collarbone down to <barra>, and only a narrow strip of her body shows at each side. It must never look like a small, child-size, cropped or shrunken piece; the <cor do gancho> <piece> she wears shows at the sides and below it. On <cama ou móvel> on the left side of the frame lies exactly 1 empty clear plastic bag, torn open at the top.
```

**Imagens 3, 4 e 5, poses de demonstração** (escolha pelo detalhe da peça):
- **Bolsos:** `Both hands are tucked into the two side pockets up to the knuckles, thumbs outside, elbows relaxed, the pocket openings gently open; her weight rests on her right leg, her left knee slightly bent.`
- **Fenda ou lateral:** `Standing on the same spot, her body is turned about 45 degrees toward <móvel>, so the left side seam faces the lens and the left side slit is clearly visible; her left foot is slightly forward and the slit opens a few centimeters. Her left hand rests lightly on her left hip; her right arm hangs relaxed.`
- **Tecido ou caimento:** `She faces the lens straight-on. Her right hand slides flat down the front of the <piece> at mid-thigh, fingers together, the fabric softly following the palm; her left hand is tucked into the left pocket up to the knuckles.`
- **Cordão ou elástico:** `Both hands hold the two drawstring ends at the front of the waistband, as if finishing the bow, the gold tips hanging below her fingers.`
- **Cintura ou mão no quadril:** `Her right hand rests on her waist, her left arm relaxed, weight on one leg, one knee softly bent.`

## COLOR LOCK (logo depois do bloco PIECE, e de novo para a peça do saquinho ou da mão)
Use o hex medido na foto de produto (SKILL.md, Passo 1).
```
COLOR LOCK: the <COR> fabric must match the exact color of image <n>: <nome preciso da cor>, approximately hex <#xxxxxx>, same hue, same saturation, same darkness. Copy the color from image <n> only; ignore the color of any garment worn in image 1. The room's daylight must not shift it: no warm or cool tint on the fabric, no color grading, no filter, no brightening, no fading. Natural shading only: folds a little darker, lit areas a little lighter, the base color unchanged. The <COR> must not turn <desvios proibidos, ex.: brighter scarlet, orange-red, pinkish, wine-purple / lighter blue, royal blue, grayish / charcoal gray, brownish>.
```

## BODY REALISM + ANCHOR + LOCKS (sempre no fim, texto fixo)
```
BODY AND SKIN REALISM: real unretouched skin on the arms, hands and calves exactly as in image 1: natural uneven skin tone, fine creases at the knuckles and elbows, a few tiny moles. Her body keeps the same proportions as image 1, never slimmed or reshaped. No smoothing, no plastic skin, no glow. The woman is the same woman from image 1. Preserve her exact body shape and proportions, and skin tone; her hair, shoes, accessories and complementary clothing are the new ones described above, not those of image 1. Photorealistic candid photo taken with the main rear camera of a recent flagship smartphone, vertical 9:16, no AI glow. No text. No logos. BODY AND HANDS: realistic human anatomy, the person has exactly two arms and two hands, each hand clearly attached to its own arm and shoulder, natural proportions and finger count. The hands hold <only what this description names / nothing>. FACE OUT OF FRAME: the face never appears, not in the frame and not as a reflection; the mirror reflects only the room.
```

## IMAGE QUALITY (última parte dos 5 prompts; troque a peça, o tecido e o piso)
```
IMAGE QUALITY: ultra-realistic, high-resolution photograph from a flagship smartphone main camera, indistinguishable from a real photo. Tack-sharp focus on the woman and the <piece> from chin to <shoes / mid-calves na Imagem 1>, with crisp fine detail: visible weave and tiny folds of the fabric, clean stitching, <detalhes: clean sharp logo edges, individual rug fibers, ribbed texture of the tank top>. Real skin texture with visible pores and subtle natural shine. Accurate exposure, soft natural contrast, realistic light and shadows on her body matching the room light. Clean image with minimal noise. No blur, no motion blur, no grain, no haze, no low resolution, no compression artifacts, no oversharpening, no HDR look, no CGI or 3D render, no airbrushing, no cut-out edges around her body.
```
