# Blocos de animação para o Grok

Cada bloco é entregue assim: primeiro o texto REGRAS ABSOLUTAS (adaptado à peça), depois o JSON. São 10 s por bloco, formato 9:16, sem narração e sem música. Você só adapta a peça: o que ela é, as cores, os hex e qual imagem é de qual cor. A estrutura, o gancho, as regras e o ritmo ficam sempre iguais aos modelos abaixo.

**Escreva tudo por extenso:** nunca deixe `<...>` nem "(mesmo texto do BLOCO_A)" na entrega. Cada bloco precisa estar completo para colar direto no Grok.

As imagens anexadas no A (imagens geradas 1 a 7):
- **Imagem 1 (gancho):** só os antebraços e as mãos, entrando pela borda esquerda. A mão de cima segura as 3 peças abertas, uma atrás da outra; a mão pega direto no tecido, e quase toda a peça está dentro do saquinho transparente, com a borda um pouco abaixo da ponta de cima delas; a mão de baixo puxa o saquinho pela ponta de baixo.
- **Imagem 2 (gancho):** as mesmas 3 peças na mão de cima, sem o saquinho. O polegar segura as 2 de trás e os outros dedos seguram a da frente. A mão de baixo segura a barra da peça da frente. O saquinho vazio fica na cama.
- **Imagem 3 (gancho):** a peça da frente já caiu para fora do quadro; a mão de cima segura a do meio e a de trás, com o polegar, e a mão de baixo segura a barra da do meio. Mesmo enquadramento da imagem 2.
- **Imagem 4 (gancho):** sobra só a peça de trás, na mão de cima, com a mão de baixo na barra dela. Mesmo enquadramento da imagem 2.
- **Imagens 5, 6 e 7 (demonstrações):** ela veste cada cor, em plano fechado, com o quadro cortando no queixo.

**Ordem das cores no gancho:** a peça de trás é a última que sobra na mão e tem a mesma cor da primeira demonstração do A. As outras caem na ordem, da frente para trás. Se a peça tiver 2 ou 4 cores, ajuste o gancho para essa quantidade.

## REGRAS ABSOLUTAS: modelo do A
```
REGRAS ABSOLUTAS, VALEM MAIS QUE QUALQUER OUTRA INSTRUÇÃO:
1) ROSTO NUNCA APARECE. No gancho (imagens 1 a 4), a mulher fica fora do quadro, à esquerda: só os antebraços e as mãos entram pela borda esquerda, e a cabeça, os ombros e o corpo nunca aparecem. Nas demonstrações, a borda de cima do quadro corta sempre na altura do queixo, em todos os planos: aberto, médio e close. Quando ela anda na direção da câmera, o corpo cresce no quadro e a cabeça sai por cima, nunca entra. Nos closes, o enquadramento para abaixo do queixo. Nos giros, o cabelo cobre a nuca e o perfil fica fora do quadro. Nenhum rosto, boca, nariz ou olho no espelho, em nenhum reflexo e em nenhum quadro.
2) PRODUTO 100% FIEL À FOTO DE REFERÊNCIA DE CADA COR, EM TODOS OS QUADROS. É o mesmo modelo de <PEÇA> nas <N> cores: <DESCRIÇÃO COMPLETA DA PEÇA>. A forma não muda com o movimento: <O QUE NÃO PODE MUDAR NESSA PEÇA>. Não aparece forro, costura, botão, zíper, cinto, recorte, estampa, franja ou detalhe novo. O tecido mantém sempre o acabamento e o tom exato da foto de cada cor. Nos toques, só o pedacinho de tecido sob os dedos se mexe e volta exatamente ao lugar.<Se a blusa é usada por fora: A blusa fica sempre solta por fora da calça, cobrindo o cós, em todos os quadros.>
3) COR IDÊNTICA À IMAGEM DE CADA COR, EM TODOS OS QUADROS. <COR 1> #<HEX> (imagem 5 e as imagens do gancho em que ela aparece), <COR 2> #<HEX> (imagem 6 e as do gancho) e <COR 3> #<HEX> (imagem 7 e as do gancho). Lembre: a cor da frente aparece nas imagens 1 e 2, a do meio nas imagens 1, 2 e 3, e a de trás nas imagens 1 a 4. A luz, a exposição e o contraste ficam iguais aos das imagens anexadas do começo ao fim, inclusive nos zooms e nos closes. Sem ajuste automático de exposição, sem filtro, sem correção de cor. <COR 1> nunca fica <TONS PROIBIDOS>; <COR 2> nunca fica <TONS PROIBIDOS>; <COR 3> nunca fica <TONS PROIBIDOS>.
```

## Modelo do JSON do A
```json
{
  "bloco": "BLOCO_A",
  "destino": "Grok",
  "duracao_segundos": 10,
  "formato": "9:16",
  "referencias": {
    "primeiro_quadro": "Imagem 1 exata: só os antebraços e as mãos entrando pela borda esquerda; a mão de cima segura as <N> <PEÇAS> abertas, uma atrás da outra (<COR DA FRENTE> na frente, <COR DO MEIO> no meio e <COR DE TRÁS> atrás), com a mão pegando direto no tecido e quase toda a peça dentro do saquinho transparente, cuja borda fica um pouco abaixo da ponta de cima delas; a mão de baixo puxa o saquinho pela ponta de baixo.",
    "pecas_abertas": "Imagem 2: a mão de cima segurando as <N> peças abertas de frente, uma atrás da outra, com as bordas das cores levemente desalinhadas: o polegar segura a <COR DO MEIO> e a <COR DE TRÁS>, e os outros dedos seguram a <COR DA FRENTE>. A mão de baixo segura a barra da <COR DA FRENTE>. O saquinho vazio está na cama.",
    "duas_pecas": "Imagem 3: a peça <COR DA FRENTE> já caiu para fora do quadro; a mão de cima segura a <COR DO MEIO> na frente e a <COR DE TRÁS> atrás, com o polegar, e a mão de baixo segura a barra da <COR DO MEIO>, no mesmo lugar.",
    "uma_peca": "Imagem 4: sobra só a peça <COR DE TRÁS>, aberta de frente na mão de cima, com a mão de baixo na barra dela.",
    "demonstracoes": "Imagem 5 = <COR 1>, imagem 6 = <COR 2> e imagem 7 = <COR 3>, o mesmo modelo de <PEÇA>. Em cada corte, use a imagem da cor correspondente e preserve o formato, o comprimento, os detalhes, o tom e o enquadramento dessa imagem."
  },
  "camera": "Câmera travada no tripé, no mesmo ponto e na mesma direção das imagens anexadas. Nunca gira, nunca faz pan, nunca anda e nunca abre além do quadro da imagem, nem mostra partes do quarto que não estão nela. Variação de plano somente por zoom de aproximação a partir desse ponto: plano aberto (o enquadramento da imagem), plano médio na cintura e close de detalhe na mão e no tecido. Exposição e cor travadas iguais às imagens, inclusive nos closes. Rosto sempre fora do quadro e fora do espelho.",
  "direcao": "Ritmo de vídeo de provador para Reels: corte seco a cada 1 a 1,5 segundo, sempre alternando a cor e o tipo de plano. Nunca há um momento parado: em todo take há um passo, uma mão demonstrando ou o tecido em movimento. No gancho, a mão esquerda (a de cima) segura as peças, e a mão direita (a de baixo) faz o resto: puxa o saquinho para baixo e dá uma balançadinha leve nas peças, depois tira uma peça por vez, puxando para baixo e para fora do quadro. Mesma mulher, mesmo corpo e mesmas proporções, <CABELO, ACESSÓRIOS E CALÇADO>, mesmo quarto e mesma luz.",
  "sequencia": [
    {"tempo": "0,00–0,80 s", "acao": "GANCHO, SAQUINHO (imagem 1). A mão de baixo puxa de uma vez o saquinho transparente para baixo. O plástico estala e desliza para fora das peças."},
    {"tempo": "0,80–1,60 s", "acao": "GANCHO. A mão direita (a de baixo) joga o saquinho vazio na cama, à direita do quadro, e a mão esquerda (a de cima) dá uma balançadinha leve nas peças, que ondulam e se acomodam. Corte seco para a imagem 2."},
    {"tempo": "1,60–2,60 s", "acao": "GANCHO. A mão de baixo continua segurando a barra da peça <COR DA FRENTE>, no mesmo lugar. As <N> peças ficam abertas de frente na mão de cima, uma atrás da outra, como na imagem 2: <COR DA FRENTE> na frente, <COR DO MEIO> no meio e <COR DE TRÁS> atrás."},
    {"tempo": "2,60–3,30 s", "acao": "GANCHO. A mão direita (a de baixo) segura a barra da peça <COR DA FRENTE> e puxa para baixo, para fora do quadro; os dedos da mão esquerda soltam só essa peça. Aparece a <COR DO MEIO>, como na imagem 3. O polegar continua segurando as outras duas."},
    {"tempo": "3,30–4,00 s", "acao": "GANCHO. A mão direita volta, segura a barra da <COR DO MEIO> e puxa para baixo, para fora do quadro; a mão esquerda solta essa peça e fica só com a <COR DE TRÁS>, a última, como na imagem 4. A mão direita pega a barra dela."},
    {"tempo": "4,00–4,80 s", "acao": "GANCHO. A mão leva a peça <COR DE TRÁS> um pouco para a frente, na direção da câmera, mostrando <DETALHES PRINCIPAIS DA PEÇA>. Zoom rápido na peça e corte seco."},
    {"tempo": "4,80–6,00 s", "acao": "PLANO ABERTO, <COR DE TRÁS> (imagem X). Ela dá 2 passos na direção da câmera. <O QUE A PEÇA FAZ AO ANDAR>. O corpo cresce no quadro e a cabeça sai por cima, nunca entra."},
    {"tempo": "6,00–7,20 s", "acao": "PLANO MÉDIO NA CINTURA, <COR> (imagem X). As duas mãos vão à cintura e descem pelo quadril, e ela balança o quadril de um lado para o outro. <TEXTURA> continua igual."},
    {"tempo": "7,20–8,40 s", "acao": "PLANO ABERTO, <COR> (imagem X). Ela gira no lugar até três quartos, mostrando <DETALHE LATERAL OU DE COSTAS>. Zoom curto no detalhe."},
    {"tempo": "8,40–9,20 s", "acao": "CLOSE, <COR> (imagem X). Zoom em <DETALHE>, abaixo do queixo: dois dedos deslizam por <DETALHE> e saem."},
    {"tempo": "9,20–10,00 s", "acao": "PLANO ABERTO, <COR> (imagem X). Ela começa a andar na direção da câmera, com <BARRA OU TECIDO> balançando e o calçado à mostra."}
  ],
  "fidelidade": "Exatamente <N> peças, uma de cada cor: <COR 1> #<HEX>, <COR 2> #<HEX> e <COR 3> #<HEX>. É o mesmo modelo nas <N> cores. <DESCRIÇÃO RESUMIDA DA PEÇA>. As peças caem uma por vez, na ordem <COR DA FRENTE>, <COR DO MEIO>, e por último fica a <COR DE TRÁS>. A passagem da peça na mão para a peça no corpo é um corte seco.",
  "restricoes": "Sem rosto, reflexo de rosto, celular, texto, legenda, preço, narração ou música. No gancho, sem cabeça, ombros ou corpo no quadro, só antebraços e mãos. Sem girar, deslocar ou abrir a câmera além do enquadramento. Sem peça a mais, sem peça repetida e sem trocar a ordem das cores. Sem sacudir forte as peças. Sem duas peças saindo juntas. Sem take parado. <O QUE NÃO PODE MUDAR NA PEÇA>, sem mudar o tom ou clarear nos closes, sem marcar o corpo de outro jeito e sem emagrecer a modelo."
}
```
Regra do A: a primeira demonstração (4,80 s) é sempre da cor de trás do gancho. Depois disso, a cor nunca se repete em dois takes seguidos, e o tipo de plano também não.

## BLOCO B (anexar só as imagens 5, 6 e 7, nunca o último quadro do A)
O B **não continua o A**. Ele começa limpo, de uma das imagens de demonstração (normalmente a imagem 6), e a emenda com o A é um corte seco no editor. O primeiro quadro tem de ser de uma cor **diferente** da última cor do A.
Testado: quando o B partia do último quadro do A, o Grok reenquadrou, mostrou o rosto inteiro e reinventou a roupa.
- **Todo take do B cita a imagem da sua cor**, como no A: "PLANO MÉDIO, VERDE (imagem 6)".
- O primeiro take do B fica **no lugar**, sem passo na direção da câmera, com ação desde o primeiro quadro.
- **Cor com modelo diferente** (ex.: uma cor com outra blusa): ela **não entra no B**, e no A aparece em no máximo 2 takes. Testado: misturando os dois modelos, o Grok trocou as partes entre as cores.

### REGRAS ABSOLUTAS: modelo do B
Iguais às do A, com 3 mudanças: no item 1, tire a frase do gancho; no item 2, comece com "Neste vídeo existem <N> cores do MESMO modelo: <COR 1> (imagem 5), <COR 2> (imagem 6) e <COR 3> (imagem 7)."; no item 3, cite só a imagem de demonstração de cada cor. Escreva o texto inteiro, nunca "(mesmo texto)".

### Modelo do JSON do B
```json
{
  "bloco": "BLOCO_B",
  "destino": "Grok",
  "duracao_segundos": 10,
  "formato": "9:16",
  "referencias": {
    "primeiro_quadro": "Imagem 6 exata: <DESCRIÇÃO DA IMAGEM 6>, com o quadro cortando no queixo.",
    "demonstracoes": "Imagem 5 = <COR 1>, imagem 6 = <COR 2> e imagem 7 = <COR 3>, o mesmo modelo de <PEÇA>. Em cada corte, use a imagem da cor correspondente e preserve o formato, o comprimento, os detalhes, o tom e o enquadramento dessa imagem."
  },
  "camera": "<o texto inteiro do campo camera do A>",
  "direcao": "<o texto inteiro do campo direcao do A, sem a frase do gancho>",
  "sequencia": [
    {"tempo": "0,00–1,30 s", "acao": "PLANO ABERTO, <COR 2> (imagem 6). Ação desde o primeiro quadro, no lugar: as duas mãos vão ao quadril e ela balança o quadril de um lado para o outro."},
    {"tempo": "1,30–2,60 s", "acao": "PLANO MÉDIO NA CINTURA, <COR 3> (imagem 7). As mãos deslizam da cintura até o quadril, contornando o corpo, e ela dá meio passo para o lado."},
    {"tempo": "2,60–3,80 s", "acao": "CLOSE, <COR 1> (imagem 5). Zoom em <DETALHE DE BAIXO: barra, bolso, textura>: a palma desce até ele, as pontas dos dedos passam por cima e saem."},
    {"tempo": "3,80–5,10 s", "acao": "PLANO ABERTO, <COR 3> (imagem 7). Ela vira de lado, em perfil, e volta de frente (de costas só se houver foto da peça de costas). A peça continua igual."},
    {"tempo": "5,10–6,30 s", "acao": "CLOSE, <COR 2> (imagem 6). Zoom em <DETALHE DE CIMA: decote, gola, alça, botões>, abaixo do queixo: as pontas dos dedos percorrem o detalhe."},
    {"tempo": "6,30–7,50 s", "acao": "PLANO MÉDIO NA CINTURA, <COR 1> (imagem 5). Uma mão no quadril, a outra desliza pela lateral do quadril até a coxa, enquanto ela balança o quadril."},
    {"tempo": "7,50–8,80 s", "acao": "PLANO ABERTO, <COR 3> (imagem 7). Ela dá 2 passos na direção da câmera. O corpo cresce no quadro e a cabeça sai por cima, nunca entra."},
    {"tempo": "8,80–10,00 s", "acao": "PLANO MÉDIO NA CINTURA, <COR 2> (imagem 6). Pose final em movimento: ela leva a mão ao quadril e solta o peso numa perna, e o tecido se acomoda ao corpo."}
  ],
  "fidelidade": "É o mesmo modelo de <PEÇA> nas <N> cores: <COR 1> #<HEX>, <COR 2> #<HEX> e <COR 3> #<HEX>. <DESCRIÇÃO RESUMIDA DA PEÇA>.",
  "restricoes": "Sem rosto, reflexo de rosto, celular, texto, legenda, preço, narração ou música. Sem girar, deslocar ou abrir a câmera além do enquadramento. Sem take parado. Sem saquinho. <O QUE NÃO PODE MUDAR NA PEÇA>, sem mudar o tom ou clarear nos closes, sem marcar o corpo de outro jeito e sem emagrecer a modelo."
}
```
Se a primeira cor do B coincidir com a última do A, troque a ordem das cores do B mantendo os tipos de plano.

## Biblioteca de demonstrações (adapte os closes ao que a peça realmente tem)
Não fale de fenda se não tem fenda, nem de alça se tem manga.
**Atenção (testado):** quando a blusa cobre o cós e os bolsos, **não use** bolso, mão na cintura por baixo da blusa nem pinçar a barra da blusa. O Grok coloca a blusa para dentro e muda o modelo. Nesse caso, mostre a calça pela perna e a blusa pela manga, pelo balanço solto da barra e pelo giro.
- **Bolso:** as mãos entram até os nós dos dedos, afastam a abertura e saem.
- **Botões:** a ponta do dedo passa pelos botões do cós, um por um; zoom.
- **Fenda:** o passo abre a fenda alguns centímetros; a palma desce até a fenda.
- **Cordão ou laço:** os dedos puxam as pontas e soltam. Use em 1 take só. Nas REGRAS, diga quantas pontas existem e que nada fica pendurado nas laterais.
- **Elástico:** os polegares puxam o cós para a frente, soltam e o cós volta.
- **Cinto ou fivela:** a ponta dos dedos percorre o cinto até a fivela; zoom.
- **Manga ou babado:** dois dedos levantam a barra da manga ou o babado e soltam.
- **Gola ou decote:** os dedos percorrem o contorno da gola (o quadro para abaixo do queixo).
- **Alça:** um dedo desliza pela alça do ombro até o decote.
- **Barra dobrada ou vazada:** a palma desce pela coxa até a barra; as pontas dos dedos passam pela barra.
- **Zíper nas costas:** giro de costas e a mão passa ao lado do zíper.
- **Estampa:** a palma passa espalmada por cima da estampa; zoom na estampa.
- **Tecido ou caimento:** a palma desliza pela coxa; mãos da cintura até o quadril.
- **Comprimento ou calçado:** 2 passos na direção da câmera, com a barra e o calçado à mostra.
