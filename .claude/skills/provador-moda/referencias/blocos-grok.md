# Blocos de animação para o Grok

Cada bloco é entregue assim: primeiro o texto REGRAS ABSOLUTAS (adaptado à peça), depois o JSON. São 10 s por bloco.

## REGRAS ABSOLUTAS (antes de cada JSON)
```
REGRAS ABSOLUTAS, VALEM MAIS QUE QUALQUER OUTRA INSTRUÇÃO:
1) ROSTO NUNCA APARECE. A borda de cima do quadro corta sempre na altura do queixo, em todos os planos: aberto, médio e close. Quando ela anda na direção da câmera, o corpo cresce no quadro e a cabeça sai por cima, nunca entra. Nos closes da parte de cima, o enquadramento para abaixo do queixo. Nos giros, o cabelo cobre a nuca e o perfil fica fora do quadro. Nenhum rosto, boca, nariz ou olho em espelho, em nenhum reflexo e em nenhum quadro.
2) PRODUTO 100% FIEL À FOTO DE REFERÊNCIA DE CADA COR, EM TODOS OS QUADROS. A forma da peça nunca muda com o movimento. <Liste as medidas que não podem mudar: altura da barra, tamanho das fendas, comprimento da manga, desenho da gola, cintura, bolsos, laço…>. O tecido mantém sempre o mesmo acabamento e o tom exato da foto de cada cor (<cor: hex medido>), sem clarear, escurecer, saturar ou puxar para outro tom com a luz ou o movimento. Não aparece costura, botão, estampa, cinto, logo ou detalhe novo. Nas puxadinhas, só o pedacinho de tecido entre os dedos se mexe e volta exatamente ao lugar. <Se a blusa é usada por fora: A blusa fica sempre solta por fora da calça, cobrindo o cós, em todos os quadros; nunca é colocada para dentro, nunca é presa no cós e nunca sobe.>
3) COR IDÊNTICA À IMAGEM DE CADA COR, EM TODOS OS QUADROS. <cor 1: hex>, <cor 2: hex>, <cor 3: hex>. A luz, a exposição e o contraste ficam iguais aos das imagens anexadas do começo ao fim, inclusive nos zooms e nos closes. Sem ajuste automático de exposição, sem filtro, sem correção de cor. O tecido não clareia, não escurece, não satura e não puxa para outro tom (<desvios proibidos por cor, ex.: vermelho nunca escarlate ou alaranjado; preto nunca acinzentado; azul nunca royal>).
```

## Campo "camera" (texto fixo nos dois blocos)
```
Câmera travada no tripé, no mesmo ponto e na mesma direção das imagens anexadas. Nunca gira, nunca faz pan, nunca anda e nunca abre além do quadro da imagem, nem mostra partes do cenário que não estão nela. Variação de plano somente por zoom de aproximação a partir desse ponto: plano aberto (o enquadramento da imagem), plano médio na cintura e close de detalhe na mão e no tecido. Rosto sempre fora do quadro e fora do espelho.
```

## Campo "direcao" (texto fixo, troque só a descrição da mulher)
```
Ritmo de vídeo de provador para Reels: corte seco a cada 1 a 1,5 segundo, sempre alternando a cor e o tipo de plano. Nunca há um momento parado: em todo take há um passo, uma mão demonstrando ou o tecido em movimento. Mesma mulher, <corpo>, <cabelo novo>, <acessórios>, <calçado>, mesmo cenário e mesma luz.
```

## Estrutura do BLOCO A (anexar as imagens geradas 1 a 5)
| Tempo | Take |
|---|---|
| 0,00–0,80 | Gancho: rasga a selagem do saquinho com as duas mãos |
| 0,80–1,80 | Gancho: uma mão tira a peça dobrada e a outra joga o saquinho vazio na cama ou no móvel ao lado |
| 1,80–3,00 | Gancho: segura a peça pelos pontos de pegada, sacode, a peça abre de frente como na imagem 2, com o tamanho do corpo dela (nunca pequena), zoom rápido, corte seco |
| 3,00–4,30 | PLANO ABERTO, cor 1: 2 passos na direção da câmera |
| 4,30–5,50 | CLOSE, mesma cor: detalhe (tecido, cordão, fenda…) |
| 5,50–6,80 | PLANO MÉDIO, cor 2: bolsos, cintura ou elástico |
| 6,80–8,00 | PLANO ABERTO, cor 3: passo de lado ou giro de três quartos, zoom curto no detalhe |
| 8,00–9,00 | CLOSE, cor 1: puxadinha na manga, alça ou barra |
| 9,00–10,00 | PLANO ABERTO, cor 2: começa a andar na direção da câmera (o B continua daqui) |

## Estrutura do BLOCO B (anexar só as imagens 3, 4 e 5, nunca o último quadro do A)
O B **não continua o A**. Ele começa limpo, de uma das imagens geradas, e a emenda com o A é um corte seco no editor.
Testado: quando o B partia do último quadro do A (ela no meio do passo, com a cabeça saindo do quadro), o Grok reenquadrou, mostrou o rosto inteiro e reinventou a roupa.
- O primeiro quadro do B é a imagem de uma cor **diferente** da última cor do A, copiada exatamente.
- **Todo take do B cita a imagem da sua cor**, como no A: "PLANO MÉDIO, AZUL-MARINHO (imagem 3)".
- O primeiro take do B fica **no lugar**, sem passo na direção da câmera.
- **Cor com modelo diferente** (ex.: uma cor com outra blusa): ela **não entra no B**. O B alterna só as cores do mesmo modelo e anexa só as imagens delas. No A, ela aparece em no máximo 2 takes. Testado: no B, misturando os dois modelos, o Grok trocou as partes entre as cores. A azul ganhou a manga de babado e a preta ficou cropped, com o laço à mostra.

| Tempo | Take |
|---|---|
| 0,00–1,30 | PLANO ABERTO, cor diferente da última do A, desde o primeiro quadro da imagem dessa cor: as mãos vão ao quadril, com balanço no lugar |
| 1,30–2,60 | PLANO MÉDIO, outra cor: bolsos e balanço do quadril |
| 2,60–3,80 | CLOSE, mesma cor: a palma desliza até a barra ou o detalhe |
| 3,80–5,10 | PLANO ABERTO, outra cor: giro no lugar até três quartos de costas e volta |
| 5,10–6,30 | CLOSE, outra cor: os dedos passam pela gola, manga ou alça (sem o queixo) |
| 6,30–7,50 | PLANO MÉDIO: uma mão no bolso, a outra pinça a lateral e solta |
| 7,50–8,80 | PLANO ABERTO: 2 passos na direção da câmera |
| 8,80–10,00 | PLANO MÉDIO: pose final em movimento, termina com o tecido se acomodando |

Regra: a cor nunca se repete em dois takes seguidos, e o tipo de plano também não.

## Biblioteca de demonstrações (escolha pelo que a peça tem)
**Atenção (testado):** quando a blusa cobre o cós e os bolsos, **não use** bolso, mão na cintura por baixo da blusa nem pinçar a barra da blusa. O Grok coloca a blusa para dentro e muda o modelo. Nesse caso, mostre a calça pela perna (palma na coxa, passos, giro) e a blusa pela manga, pelo balanço solto da barra e pelo giro.
- **Bolso:** as mãos entram até os nós dos dedos, afastam a abertura e saem.
- **Fenda:** o passo abre a fenda alguns centímetros; a palma desce até a fenda.
- **Cordão:** os dedos puxam as pontas do laço e soltam; zoom nas ponteiras. Use em 1 take só. Nas REGRAS, diga quantas pontas existem e que nada fica pendurado nas laterais (testado: o Grok inventou tiras soltas dos dois lados).
- **Elástico:** os polegares puxam o cós para a frente, soltam e o cós volta.
- **Cinto ou fivela:** a ponta dos dedos percorre o cinto até a fivela; zoom.
- **Manga ou babado:** dois dedos levantam a barra da manga ou o babado e soltam.
- **Gola ou decote:** os dedos percorrem o contorno da gola (o quadro para abaixo do queixo).
- **Alça:** um dedo desliza pela alça do ombro até o decote.
- **Zíper nas costas:** giro de costas e a mão passa ao lado do zíper.
- **Estampa:** a palma passa espalmada por cima da estampa; zoom na estampa.
- **Tecido ou caimento:** pinça a lateral, afasta e solta; a palma desliza pela coxa.
- **Comprimento ou calçado:** 2 passos na direção da câmera, com a barra e o calçado à mostra.

## Campos "fidelidade" e "restricoes"
- **fidelidade:** a peça descrita item por item, as cores exatas e "a passagem da peça na mão para a peça no corpo é um corte seco".
- **restricoes:** `Sem rosto, reflexo de rosto, celular, texto, legenda, preço, narração ou música. Sem girar, deslocar ou abrir a câmera além do enquadramento. Sem segunda peça no saquinho (no A). Sem take parado. Sem <tudo o que mudaria a peça: encurtar, alongar, mudar a gola, colocar cinto, estampa, botões>, sem marcar o corpo e sem emagrecer a modelo.`
