# Blocos de animação para o Grok

Cada bloco é entregue num **único bloco de código**: primeiro o texto REGRAS ABSOLUTAS (adaptado à peça), uma linha em branco e depois o JSON, tudo junto para copiar e colar no Grok de uma vez. Nunca separe as regras do JSON. São 10 s por bloco.

## REGRAS ABSOLUTAS (no mesmo bloco de código, antes do JSON)
```
REGRAS ABSOLUTAS, VALEM MAIS QUE QUALQUER OUTRA INSTRUÇÃO:
0) FORMA TRAVADA (sempre a primeira regra; na entrega ela vira a regra 1 e as outras são renumeradas): <A PEÇA É … DO … ATÉ …>. <Costuras: "Não existe nenhuma costura horizontal…" ou "A única costura … é …">. Não existe <invenções típicas desse tipo de peça: babado, peplum, saia, camada, pala, cinto, pregas…>. <Forma pela geometria: laterais, barra, comprimento>. <Estampa, se tiver: desenho, escala e cores que não mudam e não somem>. A forma é exatamente a das imagens de referência em todos os quadros e não muda com nenhum movimento.
1) PRIMEIRO QUADRO = IMAGEM <1 no A / 3 no B>, IGUAL. <No A: Do 0,00 ao 3,00 s ela continua vestindo a <peça da cor do gancho> e o <look complementar> da imagem 1. A roupa do corpo não muda, não troca de cor e não vira outra peça antes do corte seco dos 3,00 s.>
2) ROSTO NUNCA APARECE. A borda de cima do quadro corta sempre na altura do queixo, em todos os planos: aberto, médio e close. Quando ela anda na direção da câmera, o corpo cresce no quadro e a cabeça sai por cima, nunca entra. A câmera nunca inclina para cima. Nos closes da parte de cima, o enquadramento para abaixo do queixo. Nos giros, o cabelo cobre a nuca e o perfil fica fora do quadro. Nenhum rosto, boca, nariz ou olho em espelho, em nenhum reflexo e em nenhum quadro. <No B: Neste bloco ela não anda na direção da câmera e não gira de frente para a lente.>
3) <SÓ PARA PEÇA DE CIMA OU DE BAIXO: É UMA <BLUSA CURTA / SAIA…>, NUNCA UM VESTIDO. Em todos os quadros o look é: <peça> + <look complementar> + <calçado>. A peça termina <altura exata da barra>; <o look complementar> aparece sempre <até onde>. A peça nunca cresce, nunca vira vestido, túnica ou peça longa, e o <look complementar> nunca some.>
4) PRODUTO 100% FIEL À FOTO DE REFERÊNCIA DE CADA COR, EM TODOS OS QUADROS. A forma da peça nunca muda com o movimento. <Liste as medidas que não podem mudar: altura da barra, tamanho das fendas, comprimento da manga, desenho da gola, cintura, bolsos, laço…>. O tecido mantém sempre o mesmo acabamento e a cor exata. Não aparece costura, botão, estampa, cinto, logo ou detalhe novo. Nas puxadinhas, só o pedacinho de tecido entre os dedos se mexe e volta exatamente ao lugar.
```

## Campo "forma_travada" (logo depois de "formato", nos dois blocos)
Uma frase com a forma da peça pela geometria, as costuras que existem, o único franzido ou prega e a lista do que não existe. Termine com "Igual às imagens X e Y em todos os quadros". Nos takes, o campo "veste" diz "<cor> igual à imagem X". Nas ações, troque "barra balançando" por "a peça acompanha o corpo, lisa" quando a peça não for rodada.

## Campo "camera" (texto fixo nos dois blocos)
```
Câmera travada no tripé, no mesmo ponto e na mesma direção das imagens anexadas. Nunca gira, nunca inclina, nunca faz pan, nunca anda e nunca abre além do quadro da imagem, nem mostra partes do cenário que não estão nela. Variação de plano somente por zoom de aproximação a partir desse ponto: plano aberto (o enquadramento da imagem), plano médio na cintura e close de detalhe na mão e no tecido. Rosto sempre fora do quadro e fora do espelho.
```

## Campo "direcao" (texto fixo, troque só a descrição da mulher)
```
Ritmo de vídeo de provador para Reels: corte seco a cada 1 a 1,5 segundo, sempre alternando a cor e o tipo de plano. Nunca há um momento parado: em todo take há um passo, uma mão demonstrando ou o tecido em movimento. Mesma mulher, <corpo>, <cabelo>, <acessórios>, <calçado>, mesmo cenário e mesma luz.
```

## Estrutura do BLOCO A (anexar a imagem 1 primeiro, depois 2, 3, 4 e 5)
Cada take da sequência tem o campo **"veste"**, dizendo a cor da peça e o look complementar daquele take. Nos 3 takes do gancho, "veste" é sempre a cor do gancho, igual à imagem 1.

| Tempo | Take |
|---|---|
| 0,00–0,80 | Gancho: rasga a selagem do saquinho com as duas mãos |
| 0,80–1,80 | Gancho: uma mão tira a peça dobrada e a outra joga o saquinho vazio na cama ou no móvel ao lado |
| 1,80–3,00 | Gancho: segura a peça pelos pontos de pegada, sacode, a peça abre de frente como na imagem 2, zoom rápido, corte seco |
| 3,00–4,30 | PLANO ABERTO, cor 1: 2 passos na direção da câmera |
| 4,30–5,50 | CLOSE, mesma cor: detalhe (tecido, cordão, fenda…) |
| 5,50–6,80 | PLANO MÉDIO, cor 2: bolsos, cintura ou elástico |
| 6,80–8,00 | PLANO ABERTO, cor 3: passo de lado ou giro de três quartos, zoom curto no detalhe |
| 8,00–9,00 | CLOSE, cor 1: puxadinha na manga, alça ou barra |
| 9,00–10,00 | PLANO ABERTO, cor 2: passo de lado e volta |

## Estrutura do BLOCO B (anexar a imagem 3 primeiro, depois a 4)
Não use o último quadro do A: ele sai borrado e faz a peça mudar de forma. O B começa na imagem 3. Todo take tem o campo **"veste"**.
No B ela fica **sempre de frente ou levemente de lado**: sem andar na direção da câmera, sem giro e **sem costas**. As costas já aparecem no A, e no teste o Grok mostrou o rosto e inventou outra parte de trás, deixando a peça maior. Por isso o B usa só as duas cores que têm imagem de frente (3 e 4), alternando entre elas.
Nas REGRAS ABSOLUTAS do B entram mais duas regras: **"AS COSTAS NÃO APARECEM NESTE BLOCO"** e **"MESMO TAMANHO DAS IMAGENS 3 E 4"**, com a altura exata da barra e "não fica mais larga, mais comprida nem mais solta em nenhum quadro".

| Tempo | Take |
|---|---|
| 0,00–1,30 | PLANO ABERTO, cor da imagem 3: parte da pose da imagem 3 e as mãos vão ao quadril, pés no lugar |
| 1,30–2,60 | PLANO MÉDIO, cor da imagem 4: bolsos e balanço do quadril |
| 2,60–3,80 | CLOSE, cor da imagem 3: os dedos passam pela gola, manga ou alça (sem o queixo) |
| 3,80–5,10 | PLANO ABERTO, cor da imagem 4: passo de lado e volta |
| 5,10–6,30 | PLANO MÉDIO, cor da imagem 3: uma mão no bolso, a outra pinça a lateral e solta |
| 6,30–7,50 | CLOSE, cor da imagem 4: outro detalhe (elástico, barra, tecido) |
| 7,50–8,80 | PLANO ABERTO, cor da imagem 3: passo de lado para o outro lado e volta |
| 8,80–10,00 | PLANO MÉDIO, cor da imagem 4: pose final em movimento, levemente de lado, termina com o tecido se acomodando |

Regra: a cor nunca se repete em dois takes seguidos, e o tipo de plano também não.

## Biblioteca de demonstrações (escolha pelo que a peça tem)
- **Bolso:** as mãos entram até os nós dos dedos, afastam a abertura e saem.
- **Fenda:** o passo abre a fenda alguns centímetros; a palma desce até a fenda.
- **Cordão:** os dedos puxam as pontas do laço e soltam; zoom nas ponteiras.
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
