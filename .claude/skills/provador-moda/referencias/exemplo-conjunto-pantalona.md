# Exemplo aprovado: conjunto plus size de blusa e calça pantalona (azul-marinho, preto, vermelho)

Aprovado depois de vários testes no Grok. As lições estão na seção 7 do SKILL.md.

Peça: conjunto de crepe fosco. Blusa com decote em V e manga godê; calça pantalona reta com cós de elástico, faixa em laço e bolsos laterais | Cores: azul-marinho, preto, vermelho
**Atenção:** a azul-marinho tem **outro modelo de blusa** (capinha de babado, cropped). Por isso ela aparece só no Bloco A, em 2 takes.
Hex medido nas fotos de produto: preto `#181619`, vermelho cereja `#9b0415`, azul-marinho `#0f1a30`. A modelo da foto 1 vestia um vermelho mais vivo, `#d10e1c`. Esse vermelho foi ignorado: vale só o da foto de produto.
Look: só o conjunto | Calçado: sandália nude de salto com tiras finas | Acessórios: relógio dourado, pulseira dourada fina e colar curto dourado com pingente pequeno
Gancho: veste preto · saquinho com o vermelho
Cenário: hall com porta branca, palmeira em vaso branco à esquerda, painel ripado de madeira e aparador branco com tulipas à direita, porcelanato branco marmorizado.
A pessoa mandou 7 fotos em vez de 5. A mulher de vermelho com o rosto cortado foi usada como modelo, e as extras como produto. A decisão foi declarada em uma linha, sem perguntar.

## Imagens (Nano Banana)
São os 5 prompts do modelo-padrão (`prompts-imagem.md`), com:
- um bloco THE SET para preto e vermelho e outro bloco THE NAVY SET para azul;
- COLOR LOCK com o hex de cada cor que aparece na imagem;
- Imagem 2: blusa vermelha segurada pela gola e calça vermelha pelo cós, lado a lado; saquinho vazio no aparador.
- Imagem 3: azul, com as mãos nas pontas do laço. Imagem 4: vermelho, com as mãos nos bolsos. Imagem 5: preto, virada 45 graus, com a mão no quadril.
- Para a próxima vez: como a blusa cobre o cós, prefira na Imagem 4 uma pose que não mexa na barra (ex.: palma na coxa). Veja a lição 5.

## BLOCO A (aprovado de primeira, com as REGRAS coladas junto)
Segue a estrutura de `blocos-grok.md`. Gancho de 3 s, depois os takes: preto aberto (2 passos na direção da câmera), preto close (palma na coxa), azul médio (laço), vermelho aberto (giro de três quartos e zoom na manga), preto close (manga), azul aberto (começa a andar).

## BLOCO B (versão final aprovada). Anexar: só as imagens 4 e 5
```
REGRAS ABSOLUTAS, VALEM MAIS QUE QUALQUER OUTRA INSTRUÇÃO:
1) ROSTO NUNCA APARECE. A borda de cima do quadro corta sempre na altura do queixo, em todos os planos: aberto, médio e close. Quando ela anda na direção da câmera, o corpo cresce no quadro e a cabeça sai por cima, nunca entra. Nos giros, o perfil fica fora do quadro. Nenhum rosto, boca, nariz ou olho em reflexo, em nenhum quadro.
2) PRODUTO 100% FIEL ÀS IMAGENS ANEXADAS, EM TODOS OS QUADROS. Neste vídeo só existem 2 cores do MESMO modelo: preto (imagem 5) e vermelho (imagem 4). BLUSA: decote em V até o meio do peito; manga godê curta que abre em sino até logo acima do cotovelo (nunca sem manga, nunca babado na cava, nunca capinha); corpo soltinho; barra arredondada no alto do quadril, sempre solta por fora da calça, cobrindo o cós e o nó do laço. A blusa nunca é cropped, nunca termina na cintura, nunca vai para dentro da calça e nunca sobe. CALÇA: cós alto de elástico escondido sob a blusa; UMA faixa do mesmo tecido amarrada em UM laço na frente, um pouco à esquerda do centro, com SÓ 2 pontas, as duas saindo do laço na frente e caindo juntas até o meio da coxa; nas laterais do quadril não existe nenhuma tira, fita, ponta ou faixa pendurada; bolsos laterais; perna reta e larga inteira, sem cortes, barra encostando no peito do pé. Não aparece costura, corte, botão, zíper, fivela, estampa ou detalhe novo.
3) COR IDÊNTICA À IMAGEM DE CADA COR, EM TODOS OS QUADROS. Preto fosco #181619 (imagem 5) e vermelho cereja fechado #9b0415 (imagem 4). A luz, a exposição e o contraste ficam iguais aos das imagens do começo ao fim, inclusive nos zooms e nos closes. Sem ajuste automático de exposição, sem filtro, sem correção de cor. O vermelho nunca fica escarlate, alaranjado ou rosado; o preto nunca fica acinzentado.
```
```json
{
  "bloco": "BLOCO_B",
  "destino": "Grok",
  "duracao_segundos": 10,
  "formato": "9:16",
  "referencias": {
    "primeiro_quadro": "Imagem 5 exata: a mulher de conjunto preto, virada 45 graus, com a mão esquerda no quadril, a blusa solta por fora cobrindo o cós e o quadro cortando no queixo.",
    "demonstracoes": "Imagem 4 = vermelho e imagem 5 = preto, o mesmo modelo de conjunto. Em cada corte, use a imagem da cor correspondente e preserve o formato, o comprimento da blusa, o laço, o tom e o enquadramento dessa imagem."
  },
  "camera": "Câmera travada no tripé, no mesmo ponto e na mesma direção das imagens anexadas. Nunca gira, nunca faz pan, nunca anda e nunca abre além do quadro da imagem, nem mostra partes do hall que não estão nela. Variação de plano somente por zoom de aproximação a partir desse ponto: plano aberto (o enquadramento da imagem), plano médio na cintura e close de detalhe na mão e no tecido. Exposição e cor travadas iguais às imagens, inclusive nos closes. Rosto sempre fora do quadro.",
  "direcao": "Ritmo de vídeo de provador para Reels: corte seco a cada 1 a 1,5 segundo, alternando preto e vermelho e o tipo de plano. Nunca há um momento parado: em todo take há um passo, uma mão demonstrando ou o tecido em movimento. Mesma mulher, mesmo corpo plus size curvilíneo e mesmas proporções, cabelo preso para trás, relógio, pulseira e colar curto dourados, sandália nude de tiras finas, mesmo hall com a porta branca e mesma luz.",
  "sequencia": [
    {"tempo": "0,00–1,30 s", "acao": "PLANO ABERTO, PRETO (imagem 5). Ação desde o primeiro quadro, no lugar: a mão esquerda sai do quadril e ela vira de frente com um passo no lugar. A perna larga da calça balança, a manga godê abre e a blusa balança solta por fora, cobrindo o cós."},
    {"tempo": "1,30–2,60 s", "acao": "PLANO MÉDIO NA CINTURA, VERMELHO (imagem 4). As mãos saem dos bolsos devagar, sem levantar a barra da blusa, e os braços ficam soltos. Ela balança o quadril de um lado para o outro e a barra arredondada balança solta."},
    {"tempo": "2,60–3,80 s", "acao": "CLOSE, VERMELHO (imagem 4). Zoom na coxa: a palma desliza pela frente da perna da calça, da coxa até o joelho, e o crepe acompanha a mão e cai reto. O vermelho continua cereja fechado."},
    {"tempo": "3,80–5,10 s", "acao": "PLANO ABERTO, PRETO (imagem 5). Ela gira no lugar até ficar de três quartos de costas e volta. As pernas largas e as mangas godê abrem com o giro, e a blusa continua solta, cobrindo o cós."},
    {"tempo": "5,10–6,30 s", "acao": "CLOSE, VERMELHO (imagem 4). Zoom na manga: dois dedos levantam a barra da manga godê e soltam, e a manga cai de volta em sino."},
    {"tempo": "6,30–7,50 s", "acao": "PLANO MÉDIO NA CINTURA, PRETO (imagem 5). Braços soltos, ela dá meio passo para o lado e volta. A barra arredondada da blusa balança solta por fora, cobrindo o cós."},
    {"tempo": "7,50–8,80 s", "acao": "PLANO ABERTO, VERMELHO (imagem 4). Ela dá 2 passos na direção da câmera, com a barra da calça balançando e a sandália nude à mostra. O corpo cresce no quadro e a cabeça sai por cima, nunca entra."},
    {"tempo": "8,80–10,00 s", "acao": "PLANO MÉDIO NA CINTURA, PRETO (imagem 5). Pose final em movimento: a palma desliza pela lateral da calça na altura da coxa, abaixo da barra da blusa. A outra mão descansa no quadril por cima da blusa, e a blusa se acomoda solta, cobrindo o cós."}
  ],
  "fidelidade": "Só preto (#181619) e vermelho cereja (#9b0415), o mesmo modelo de conjunto de crepe fosco e opaco. Blusa com decote em V, manga godê curta em sino até acima do cotovelo, corpo soltinho e barra arredondada no alto do quadril, sempre por fora, cobrindo o cós. Calça com cós de elástico, uma faixa com um laço na frente e só 2 pontas saindo do laço, bolsos laterais e perna reta e larga inteira, até o peito do pé.",
  "restricoes": "Sem rosto, reflexo de rosto, celular, texto, legenda, preço, narração ou música. Sem girar, deslocar ou abrir a câmera além do enquadramento. Sem take parado. Sem azul-marinho. Sem tiras, fitas, pontas ou faixas penduradas nas laterais do quadril; sem segundo laço; sem mais de 2 pontas. Sem blusa cropped, sem blusa terminando na cintura, sem blusa para dentro da calça, sem levantar a barra da blusa. Sem tirar a manga, sem babado na cava, sem capinha. Sem mudar o tom, clarear nos closes ou aplicar filtro. Sem encurtar a calça, cortar a perna, abrir em boca de sino, colocar cinto, fivela, estampa, botões ou zíper, marcar o corpo ou emagrecer a modelo."
}
```
