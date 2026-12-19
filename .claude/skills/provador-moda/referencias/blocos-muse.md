# Prompts de animação para o Muse

O Muse faz **um vídeo por imagem inicial** e não lembra do prompt anterior. Ele também se confunde fácil. Por isso:

- **5 prompts**, cada um com 1 imagem anexada como primeiro quadro:
  1. **Gancho 1** (imagem 1): a mão direita puxa o saquinho, joga na cama e a esquerda dá uma balançadinha leve nas peças. Uns 4 s.
  2. **Gancho 2** (imagem 2): a mão direita tira a peça da frente, depois a do meio, e as duas mãos arrastam a última um pouco para a frente. Uns 6 s.
  3. **Demonstração cor 1** (imagem 5), **cor 2** (imagem 6) e **cor 3** (imagem 7), 10 s cada.
- Prompt **em inglês**, sem fala. Cada um repete tudo: o que tem na imagem, câmera, fundo, rosto fora do quadro, peça (tecido, cor, tamanho adulto) e o AVOID.
- **Mãos sempre nomeadas:** "LEFT hand (the upper hand, near the top)" segura as peças; "RIGHT hand (the lower hand, near the bottom)" puxa o saquinho e tira as peças.
- **Ações numeradas por segundo, uma por vez.** Diga quantas peças ficam na mão depois de cada ação e que a peça que saiu nunca volta.
- **Câmera totalmente parada, sem zoom.** Nas demonstrações ela **não anda na direção da câmera** (a cabeça entraria no quadro): só passo para o lado, mãos, quadril e giro no lugar.
- O corte e o ritmo ficam na **montagem** (CapCut ou parecido). Mande o roteiro de montagem junto.

## Estrutura de cada prompt

```
IMAGE-TO-VIDEO. Use the attached image as the exact first frame. Keep everything exactly as in the image.

WHAT IS IN THE IMAGE: <o que se vê, com as mãos nomeadas e as peças contadas por cor e posição>.

CAMERA: Completely static, locked-off tripod shot. No zoom, no pan, no tilt, no shake, no reframing. Vertical 9:16.

BACKGROUND: Exactly as in the image and completely still: <fundo>. Nothing in the background moves, no lighting changes.

NO FACE: <gancho: only the two forearms and hands are ever in the frame; no face, head, shoulders or body> / <demo: the top edge of the frame stays at her chin; her face never enters the frame and never appears in any reflection>.

PRODUCT: <peça, tecido, cores com hex, tamanho adulto>. Keep the shape, size, fabric and colors exactly as in the image in every frame.

ACTION (slow, smooth, one thing at a time):
0–1s: ...
...

AVOID: <lista>
```

## Montagem (padrão)

- **Vídeo A (uns 10 s):** Gancho 1 (até a balançadinha, uns 3–4 s) → corte → Gancho 2 inteiro (uns 5–6 s) → corte → pedaços de 1 a 1,5 s das demonstrações, alternando as cores e começando pela cor da última peça do gancho.
- **Vídeo B (10 s):** só pedaços de 1 a 1,5 s das 3 demonstrações, alternando as cores, começando por uma cor diferente da última do A.
