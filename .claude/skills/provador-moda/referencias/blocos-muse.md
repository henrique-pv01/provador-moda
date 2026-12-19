# Prompts de animação para o Muse

São sempre **2 blocos, 2 prompts de animação**, como no Grok:
- **BLOCO A** (10 s): anexar as imagens 1 a 7, primeiro quadro = imagem 1. Gancho de uns 6 s (2 s por ação: saquinho, preta, roxa) e depois só cortes de demonstração.
- **BLOCO B** (10 s): anexar só as imagens 5, 6 e 7, primeiro quadro = a cor diferente da última do A. Só demonstrações.

O Muse entende pouco, então **o prompt é curto**, na estrutura da skill clonar-video-muse (IMAGE-TO-VIDEO, CAMERA, BACKGROUND, PRODUCT, ACTION, AVOID), sem textos longos:
- Prompt **em inglês**, tudo por extenso. **Sem copy e sem narração:** escreva "SILENT VIDEO: no narration, no voice, no talking, no music".
- **Cabide:** só na última peça e só se as imagens tiverem o cabide de pregador (veja SKILL.md, 4.5). Sem cabide nas imagens, escreva "no hanger" no gancho e no AVOID.
- **Mãos sempre nomeadas:** "LEFT hand (the UPPER hand)" segura as peças; "RIGHT hand (the LOWER hand)" puxa o saquinho e tira as peças.
- **Linha do tempo por segundo, uma ação por vez.** Cada corte diz "HARD CUT TO IMAGE X" e repete o que aparece nela. Depois de cada peça que sai, diga quantas sobram na mão e que a peça que saiu nunca volta.
- **Câmera parada, sem zoom.** Cada plano usa o enquadramento exato da imagem daquele corte. Nas demonstrações: passos para a frente (o corpo cresce e a cabeça sai por cima do quadro, nunca entra), mãos passando pela peça e viradinha de lado. Nunca de costas se não houver foto da peça de costas.
- Repita no prompt: o que tem em cada imagem, sem rosto, peça (tecido, cores com hex, tamanho adulto) e o AVOID.

## Gancho (padrão combinado)
Plano contínuo da imagem 1, **sem corte e sem balançadinha** (no Muse a balançadinha vira alisar a peça):
1. A direita puxa o saquinho para baixo até ele sair por baixo do quadro; ele fica lá embaixo e não volta.
2. Logo em seguida, a direita pega a barra da peça da frente e puxa para baixo, para fora do quadro, igual ao saquinho.
3. Proíba no prompt: alisar, passar a mão ou tocar a frente das peças.
4. Use as imagens 2, 3 e 4 como **quadros-chave com tempo marcado** (ex.: "at 2.3s the frame looks exactly like IMAGE 3"). A mão direita fica embaixo, perto da borda de baixo, e só alcança a barra, sem braço cruzando as peças. O enquadramento das imagens 1 a 4 fica até os 5 s, e o corpo da modelo não aparece antes do corte.
4. A direita volta, pega a barra da do meio e tira do quadro, deixando só a última. (Aprovado no Muse: não mude.)
5. A direita pega a barra da última, e as duas mãos arrastam a peça um pouco para a frente.
6. Corte para as demonstrações, começando pela cor da última peça.

## Regras que o Muse precisa ouvir sempre
- Peça tirada no gancho: a mão direita puxa e **solta na hora**, a peça cai no chão, para fora do quadro, e nunca fica na mão.
- Nas demonstrações, repita o **caimento da foto** em cada corte (ex.: regata solta: "loose, roomy and flowing, with extra fabric at the sides, never tight or clinging") e ponha "the garment becoming tight or clinging to the body" no AVOID.
- **IDENTITY LOCK sempre**, mesmo no prompt curto, nos dois blocos: mesma mulher, mesmo corpo, pele, cabelo, acessórios, short e tênis; "do NOT replace her with another woman".
