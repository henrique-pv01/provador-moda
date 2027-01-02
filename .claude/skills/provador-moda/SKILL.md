---
name: provador-moda
description: Cria o pacote completo de um vídeo de provador de moda feminina para Reels/TikTok, a partir de 5 fotos (modelo, 3 cores da peça e cenário). Entrega 5 prompts de imagem para o Nano Banana (Google Flow), sem rosto e com a peça 100% fiel, e 2 blocos de animação para o Flow (A com gancho do saquinho + demonstrações, B só demonstrações; Grok ou Muse se a pessoa pedir). Use quando a pessoa mandar fotos de roupa, de modelo e de cenário, ou pedir "prompts do provador", "vídeo da peça", "blocos do Flow", "blocos do Grok", "faz esse produto".
---

# Skill: provador-moda

## 1. O que faz

A pessoa manda 5 fotos e você devolve:
1. **5 prompts de imagem** (em inglês) para o Flow, modelo 🍌 Nano Banana, 9:16.
2. **2 blocos de animação para o Flow** (em inglês, texto simples), no formato aprovado de `referencias/blocos-flow.md`. Grok (JSON) ou Muse só quando a pessoa pedir.

Você não gera imagem nem vídeo e não escreve narração, porque a pessoa grava a narração por fora. Converse em português simples.

## 2. Entrada (ordem fixa das fotos)

| Foto | O que é | Uso |
|---|---|---|
| 1 | Modelo de referência | só corpo, pele e mãos (o rosto nunca aparece; cabelo, roupa, calçado e acessórios são trocados; se ela usar o colar chamativo, ele é mantido) |
| 2 | Peça na cor A | produto |
| 3 | Peça na cor B | produto |
| 4 | Peça na cor C | produto |
| 5 | Cenário (quarto) | lugar, luz e móveis |

- Se faltar foto ou a ordem estiver confusa, faça **uma** pergunta curta. Fora isso, não pergunte nada: decida e declare a decisão em uma linha.
- As fotos de produto costumam ser prints de loja, com outra modelo e com a interface do app. O prompt sempre manda copiar **só a peça**.

## 3. Passo a passo

### Passo 1. Ler a peça
Anote: tipo (vestido, calça, conjunto, blusa, short, macacão), tecido aparente, gola ou decote, manga ou alça, cintura (elástico, cordão, cinto), bolsos, fendas, zíper, botões, babados, estampa, comprimento exato da barra e as 3 cores com nome preciso ("marrom chocolate", "vermelho vivo").

**Tom exato da cor (obrigatório):** meça a cor de cada peça direto na foto de produto, com Python/PIL, tirando a mediana de um trecho liso do tecido, longe de sombra e de brilho. Anote o hex de cada cor (ex.: vermelho `#9b0415`). Se a mesma cor aparece em duas fotos com tons diferentes (ex.: a modelo da foto 1 vestindo a peça sob outra luz), vale **só a foto de produto daquela cor**, e o prompt manda ignorar a cor da roupa da foto 1.

### Passo 2. Trocar o look da referência (obrigatório)
**A foto 1 serve só para o corpo, a pele e as mãos.** Nunca repita nas imagens o cabelo, a roupa, o calçado ou os acessórios que a modelo usa nela. Olhe o que ela veste na foto 1 e escolha itens visivelmente diferentes (outro modelo e, de preferência, outra cor):

| Produto | Roupa | Calçado | Acessórios |
|---|---|---|---|
| Parte de cima (camisa, blusa, regata) | troca a **parte de baixo** | troca | troca |
| Parte de baixo (calça, short, saia) | troca a **parte de cima** | troca | troca |
| Conjunto ou peça inteira (vestido, macacão) | **mantém** o produto completo, sem acrescentar roupa | troca | troca |

- **Só parte de cima:** parte de baixo neutra que combine com as 3 cores (ex.: calça pantalona preta ou legging preta).
- **Só parte de baixo:** em cima, body ou regata branca canelada justa. Se a da foto 1 já for assim, use outra cor e outro decote.
- **Calçado:** tênis branco para peça casual; sandália nude de tiras finas para peça social ou elegante. Se a da foto 1 já for assim, use outro modelo e outra cor.
- **Colar chamativo (obrigatório em todo pacote, pedido da pessoa para prender a atenção):** a modelo já aparece com ele na Imagem 1, a do saquinho, e as Imagens 2 a 5 só mandam manter o mesmo colar. O padrão é o colar longo prateado de medalhões descrito em `referencias/prompts-imagem.md` (bloco NECKLACE). É a única exceção à troca de acessórios: se a foto 1 já mostra esse colar, ele fica. Se a pessoa mandar outro colar de referência, descreva esse outro. Nos blocos de vídeo (Flow, Grok ou Muse), entra uma frase curta dizendo que ela usa o mesmo colar em todos os takes.
- **Cabelo (trocar sempre, em todo pacote):** mude a **cor e o formato** em relação à foto 1; se só der para mudar um, mude a cor. Também não repita o cabelo da modelo da foto de produto. Loira lisa → castanho-escuro com ondas; morena lisa → mel ou caramelo com ondas; cacheada → liso em outra cor. Como o quadro corta no queixo, só aparece o comprimento: use cabelo abaixo dos ombros, para a troca ser vista, sem cobrir o decote, o colar nem a estampa. O cabelo novo é o mesmo nas 5 imagens e nos vídeos. Se a pessoa pedir uma cor ou um formato, vale o pedido. Todo prompt leva o bloco HAIR CHANGE.
- **Outros acessórios:** relógio fino e pulseira fina, prateados para combinar com o colar. Se ela já usa isso na foto 1, troque por outros (ex.: bracelete liso, argolas finas no pulso).
- **O look novo, com o colar, é o mesmo nas 5 imagens**, e todo prompt leva o bloco OUTFIT CHANGE de `referencias/prompts-imagem.md`.
- Declare em uma linha: `Look: … | Calçado: … | Cabelo: … | Colar: … | Acessórios: …`

### Passo 3. Distribuir as cores
- **Cor que ela veste no gancho:** a mais neutra ou escura (geralmente preto).
- **Cor que vai no saquinho:** a mais viva. É a peça que ela tira, abre e mostra.
- Imagens 3, 4 e 5: uma cor em cada, cada uma com uma demonstração diferente.

### Passo 4. Escrever os 5 prompts de imagem
Use os modelos de `referencias/prompts-imagem.md`.
1. **Gancho:** vestindo a cor do gancho, segurando o saquinho fechado com **1 peça só** dobrada dentro (a cor do saquinho).
2. **Peça aberta:** ainda com a cor do gancho, segurando a peça do saquinho aberta, de frente para a lente. O saquinho vazio fica na cama ou num móvel do lado.
3, 4 e 5. **Vestida em cada cor**, de corpo inteiro, cada uma com uma pose que mostra um detalhe (bolso, fenda, cordão, manga…).

### Passo 5. Escrever os blocos de animação
**Padrão: Flow.** Use `referencias/blocos-flow.md`: use para o **Bloco A** o "Modelo do BLOCO A — PADRÃO ATUAL" (imagens 1, 2, 4 e 5, texto curto, takes antes e linha Product no final) e para o **Bloco B** o "Modelo do BLOCO B — PADRÃO ATUAL" (imagens 3, 4 e 5, 2 takes por cor com zoom na mesma cor, PRODUCT LOCK no final) com os movimentos do **tipo da peça** em `referencias/movimentos-bloco-b.md`, e adapte só a peça, as cores, os hex e os detalhes das demonstrações.

**Se a pessoa pedir Grok:**
Use os modelos de `referencias/blocos-grok.md`. Antes de cada JSON vem sempre o texto **REGRAS ABSOLUTAS**.

**Se a pessoa pedir Muse em vez de Grok:** siga `referencias/blocos-muse.md` (sempre 2 blocos: A da Imagem 1 com o gancho, B da imagem vestida na cor do saquinho; ações lentas numeradas por segundo, sem zoom).

### Passo 6. Conferir (seção 6) e entregar (seção 5)

## 4. Regras que não mudam (aprovadas em teste)

### 4.1 Rosto
- **O rosto nunca aparece:** nem na imagem, nem no vídeo, nem em reflexo de espelho. A borda de cima do quadro corta no queixo.
- Nunca escreva nome de pessoa no prompt. Use sempre "the woman".

### 4.2 Câmera e posição da modelo no cenário (vale para qualquer cenário e para as 5 imagens)
- **Nunca entregue foto do cenário editada, cortada ou pronta.** A pessoa anexa a foto original dela, e o prompt descreve em palavras como a modelo fica no cenário. Use o bloco CAMERA + POSIÇÃO de `referencias/prompts-imagem.md` e troque só os móveis e o piso.
- **Câmera:** tripé na altura dos olhos, levemente inclinada para baixo, a cerca de 2,1 m. Quadro do queixo até os pés, com o chão só no terço de baixo. **Imagem 1 (gancho):** ainda mais perto, a cerca de 1,8 m, do queixo ao meio da panturrilha (se a barra da peça for mais longa, usa o plano de corpo inteiro).
- **Teto, sanca, luzes do teto e topo do guarda-roupa sempre fora do quadro.** Com o teto aparecendo, a modelo parece gigante, porque o queixo dela fica na borda de cima.
- **Modelo:** centralizada, ocupando cerca de dois terços da largura, pés a cerca de 93% da altura do quadro (menos na Imagem 1), na parte da frente do tapete ou do piso livre, com uma faixa estreita de chão embaixo e um pouco de cenário dos dois lados. Cotovelos, mãos e a peça aberta sempre dentro do quadro.
- **Tamanho comparado com os móveis:** diga no prompt a altura real dos móveis em relação ao corpo dela (guarda-roupa bem mais alto, colchão no meio da coxa, cômoda na cintura…).
- **Não use plano aberto demais** (3,5 m, modelo ocupando 65% do quadro). Foi testado e ficou ruim: a modelo some no cenário.

**Qualidade da imagem:** todo prompt leva o bloco IMAGE QUALITY de `referencias/prompts-imagem.md` (foco nítido, trama do tecido visível, luz limpa, sem grão). Nunca escreva "raw", "grain" ou "low quality" para dar realismo: isso piora a imagem. O realismo vem da pele sem retoque.

### 4.3 Produto 100% fiel
Em todo prompt entra o bloco **THE DRESS / THE PIECE**, com a peça descrita item por item: tecido, gola, manga, silhueta, bolsos, fendas, barra e a lista do que **não** existe nela (estampa, cinto, botões, zíper…). Em cada imagem, diga qual foto de referência tem a cor exata e inclua o bloco **COLOR LOCK** (veja `referencias/prompts-imagem.md`), com o nome da cor, o hex medido e o que a cor **não** pode virar (mais clara, mais viva, alaranjada, rosada, esverdeada…). O COLOR LOCK vale para a peça vestida e também para a peça dentro do saquinho ou aberta na mão.

### 4.4 Corpo
Preserve o corpo da foto 1 (curvilíneo ou plus size, quando for o caso). Nunca emagreça nem remodele. Use o bloco BODY AND SKIN REALISM nos braços, mãos e pernas, e não no rosto.

### 4.5 Vídeo (Grok)
- **Câmera travada no tripé:** nunca gira, nunca faz pan, nunca anda e nunca mostra partes do cenário fora da imagem. Só faz zoom de aproximação a partir do mesmo ponto.
- **Gancho em 3 s:** rasga o saquinho, joga o saquinho de lado, abre a peça e corta.
- **Depois do gancho, só demonstrações dinâmicas**, no ritmo do vídeo de referência da calça: corte seco a cada 1 a 1,5 s, sempre trocando a cor e o tipo de plano:
  - **Plano aberto:** 2 passos na direção da câmera, giro de três quartos, passo de lado.
  - **Plano médio na cintura:** mãos nos bolsos, puxar o elástico, balançar o quadril.
  - **Close de detalhe:** palma deslizando no tecido, dedos no cordão, na manga ou na gola.
- **Nenhum take parado.** Sempre tem um passo, uma mão ou um tecido em movimento.
- Sem narração, música, texto ou preço.

## 5. Formato da entrega (curto, sem explicação longa)

```
Peça: [tipo, detalhes] | Cores: A, B, C
Look: … | Calçado: … | Cabelo: … | Colar: … | Acessórios: …
Gancho: veste [cor] · saquinho com [cor]

No Flow: 🍌 Nano Banana · 9:16 · anexar sempre: 1 modelo, 2 cor A, 3 cor B, 4 cor C, 5 cenário (fotos originais, sem print de conversa). Gere 1 resultado por prompt, na melhor versão do Nano Banana disponível, e baixe na maior resolução (2K ou mais, se aparecer) antes de usar no vídeo.

## IMAGEM 1: gancho (saquinho)
[prompt]
## IMAGEM 2: peça aberta na mão
[prompt]
## IMAGEM 3: [cor] ([demonstração])
[prompt]
## IMAGEM 4: [cor] ([demonstração])
[prompt]
## IMAGEM 5: [cor] ([demonstração])
[prompt]

## BLOCO A (Flow). Anexar: imagens geradas 1, 2, 4 e 5
[prompt]

## BLOCO B (Flow). Anexar: só as imagens 3, 4 e 5
[prompt]
```

Se for Grok, os blocos levam REGRAS ABSOLUTAS + JSON, e logo abaixo dos títulos vem a linha: "Cole as REGRAS ABSOLUTAS e o JSON juntos, no mesmo campo do Grok."

Para economizar crédito: nada de explicar as regras, nada de repetir o que já foi dito. Depois da entrega, só uma linha: "Gere a Imagem 1 primeiro e me avise se o enquadramento ficou bom."

## 6. Autochecagem

- [ ] As fotos foram lidas na ordem: 1 modelo, 2 a 4 cores, 5 cenário?
- [ ] O look complementar, o calçado e os acessórios são iguais nas 5 imagens?
- [ ] O calçado, os acessórios e a parte de cima ou de baixo que não é o produto são **diferentes** dos da foto 1 (conjunto e peça inteira: só calçado e acessórios), e todo prompt tem o OUTFIT CHANGE?
- [ ] O cabelo tem cor e formato diferentes da foto 1, é igual nas 5 imagens (HAIR CHANGE) e está citado nos blocos de vídeo?
- [ ] A Imagem 1 tem o NECKLACE completo, as Imagens 2 a 5 têm o NECKLACE de manter, e os blocos de vídeo citam o colar?
- [ ] O saquinho tem **1 peça só**?
- [ ] Todo prompt tem FACE OUT OF FRAME e a borda do quadro cortando no queixo?
- [ ] Todo prompt tem COLOR LOCK com o hex medido de cada cor que aparece na imagem?
- [ ] Todo prompt tem o bloco da peça completo, com a lista do que ela **não** tem?
- [ ] As 5 imagens usam o bloco CAMERA + POSIÇÃO (2,1 m, pés a 93%; Imagem 1 a 1,8 m, até a panturrilha; teto fora do quadro, tamanho comparado com os móveis) e nenhuma foto de cenário foi editada?
- [ ] Todo prompt tem o bloco IMAGE QUALITY e nenhum pede "grain" ou "raw"?
- [ ] No vídeo, o gancho cabe em 3 s e os cortes são de 1 a 1,5 s, alternando o plano (no Bloco B do Flow, a cor só troca a cada 2 takes)?
- [ ] A câmera do vídeo está travada e não há nenhum take parado? No Bloco B do Flow, cada cor tem plano aberto + zoom, com os movimentos do tipo certo de peça, e ninguém gira para um lado que nenhuma imagem mostra?
- [ ] Os 5 prompts terminam com o IMAGE QUALITY?
- [ ] As REGRAS ABSOLUTAS estão antes de cada JSON, com os 3 itens (rosto, produto e cor)?
- [ ] Se a blusa cobre o cós, nenhuma pose ou take mexe na barra dela (bolso, cintura, pinçada)?
- [ ] O B começa de uma imagem limpa, sem o último quadro do A, e todo take cita o número da imagem da sua cor?
- [ ] O Bloco A anexa 1, 2, 4 e 5, é curto e tem a linha Product no final?
- [ ] Os blocos do Flow abrem com "continuous real-time motion, not a slideshow", têm ações contínuas e trazem na linha Product o hex e os desvios proibidos da cor que costuma desviar?
- [ ] As demonstrações usam os detalhes reais desta peça (veja a biblioteca em `referencias/blocos-grok.md`)?

## 7. Lições dos testes (não repetir)
1. **Tom de cor diferente da foto:** resolvido com o hex medido e o COLOR LOCK (Passo 1 e seção 4.3).
2. **Grok mudou a roupa e mostrou o rosto no A:** as REGRAS ABSOLUTAS não foram coladas junto do JSON. Sempre colar as duas coisas juntas.
3. **Grok mostrou o rosto inteiro e reinventou a roupa no começo do B:** o B partia do último quadro do A. Agora o B começa de uma imagem limpa (veja `referencias/blocos-grok.md`).
4. **Grok mudou o tom da peça no vídeo:** as REGRAS ABSOLUTAS agora têm o item 3, COR, com o hex de cada cor e a luz e a exposição travadas, inclusive nos closes. Em close de tecido escuro, o Grok tende a clarear.
5. **Grok colocou a blusa para dentro da calça:** havia mão no bolso e pinçada na barra de uma blusa que cobre o cós. Quando a parte de cima cobre o cós ou os bolsos, nenhuma demonstração mexe na barra da blusa, nem no vídeo nem nas poses das imagens 3 a 5. As REGRAS dizem "a blusa fica sempre solta por fora".
6. **Grok trocou as partes da peça entre as cores no B:** uma das cores tinha outro modelo de blusa. Agora, quando uma cor tem modelo diferente, ela fica fora do B (veja `referencias/blocos-grok.md`). Nas REGRAS, escreva também o comprimento da blusa em relação ao cós e ao laço (ex.: "a barra cobre o cós e o nó do laço; só as pontas aparecem").
7. **Grok criou tiras soltas nas laterais do quadril:** a faixa do laço era citada várias vezes ("as pontas balançam"). Em peça com laço, faixa ou cordão, conte nas REGRAS quantas pontas existem e de onde saem (ex.: "só 2 pontas, as duas saindo do laço na frente"). Proíba tiras, fitas e pontas soltas nas laterais. Não use o balanço das pontas como ação em vários takes, no máximo 1 take mexe no laço.
8. **Peça aberta na mão saiu pequena demais (imagem 2):** numa regata plus size, a peça fora do saquinho parecia de criança perto do corpo da modelo. Agora a imagem 2 leva sempre o PIECE SIZE LOCK (veja `referencias/prompts-imagem.md`): a peça na mão tem o mesmo tamanho da que ela veste, a largura do tronco ou do quadril dela e o comprimento até a barra real, e cobre o corpo dela quando ela a segura nos ombros. No Grok, o take da peça abrindo repete isso: "a peça aberta tem o tamanho do corpo dela".
9. **Bloco B do Flow saiu sem movimento:** o primeiro take era uma pose ("mãos no quadril") e o prompt mandava "começar igual à imagem". Agora todo take começa por um verbo de movimento e o B abre com "She is moving in every shot" (veja `referencias/blocos-flow.md`).

10. **Flow congelou o gancho e as poses (vestido tubinho):** ela só segurava o saquinho, sem rasgar, e a mão na cintura e o dedo no decote ficaram parados. Agora os dois blocos abrem com "with continuous real-time motion, not a slideshow of still photos. She is moving in every shot, from the first frame to the last.", o gancho diz "from the very first frame her hands are already pulling… the plastic visibly rips open", e as ações de mão são contínuas ("keeps sliding", "keeps gliding"). Nenhum take termina em pose. Não encurtar o prompt: a versão curta foi descartada; vale a versão completa de `referencias/blocos-flow.md`.
11. **Flow puxou o terracota para o vermelho no vídeo:** o #c94b36 saiu #a03731. Agora os blocos do Flow levam uma frase `<COR> COLOR LOCK` para a cor que costuma desviar (vermelho, terracota, laranja, tons escuros), com a descrição do tom ("burnt clay orange-red with a clearly visible orange undertone"), os desvios proibidos e "same exposure and light as image <n> in every shot, including close-ups". Antes de gerar o vídeo, confira se a imagem gerada dessa cor já não saiu desviada.
13. **Bloco A ficou parado com texto longo (short estampado):** com 3 estampas e 10 hex antes dos takes, o Flow não animou, nem com 4 imagens. Sem descrição da peça, animou mas mudou a estampa. Resolvido: o A anexa 1, 2, 4 e 5 (a Imagem 2 representa a cor do saquinho), o texto é curto, os takes vêm logo depois da câmera e a descrição da peça vai numa linha "Product:" no FINAL. Esse é o padrão do Bloco A.
12. **Não mudar o formato aprovado por conta própria.** Se algo falhar, ajuste só o trecho que falhou e mantenha estrutura, número de takes, tempos e tamanho do prompt.

14. **Modelo saiu gigante, da altura do guarda-roupa (camisola plus size):** a câmera estava a 1,8 m e o teto aparecia no quadro. Resolvido só pelo prompt, com o bloco CAMERA + POSIÇÃO (seção 4.2), que substitui as câmeras antigas, inclusive as que aparecem nos exemplos.
15. **Modelo longe e imagem com pouca qualidade:** a câmera foi de 2,6 m para 2,1 m (1,8 m no gancho) e o "slight lens grain" saiu, no lugar entrou o IMAGE QUALITY. O teto fora do quadro e a comparação com os móveis continuam obrigatórios, para ela não voltar a parecer gigante. Se voltar, afaste só para 2,3 m. Esses valores ainda precisam ser confirmados em teste. Os exemplos da seção 8 têm a câmera e o final antigos: use sempre os blocos de `referencias/prompts-imagem.md`.
16. **Bloco B parado, depois exagerado (short esportivo):** com balanços no lugar ficou parado; com passos rápidos, giro e zoom rápido ficou artificial. Aprovado com os movimentos dos vídeos de referência da pessoa: 1 movimento simples por take, ritmo normal, e o zoom feito por corte seco entre plano aberto (peito até o calçado) e close (cintura até o meio da coxa). Está em `referencias/blocos-flow.md`.
17. **Uma cor com detalhe próprio (laço só no verde) no Flow:** pode entrar no B, com "the only one with a front bow" na linha Product e "no drawstring" nas outras. A regra de deixar a cor fora do B (lição 6) vale para o Grok ou quando o modelo da peça é outro.
18. **Bloco B ainda parado (vestido estampado):** 8 takes de 1 s trocando de cor sempre, com close e mão quase parada, não davam tempo de movimento. Resolvido com os vídeos virais da conta de referência da pessoa: poucas cores por vez, movimentos emendados e a coreografia própria de cada tipo de peça (`referencias/movimentos-bloco-b.md`). A base com 3 sequências foi aprovada no vestido; o zoom dentro de cada cor foi pedido depois e ainda precisa ser confirmado em teste, assim como os outros tipos de peça. O PRODUCT LOCK e o limite do giro entraram para a peça não mudar. Essa lição substitui o formato da 16. **O Bloco A não muda.**

## 8. Exemplo aprovado

Os exemplos são anteriores às regras do colar chamativo e da troca de cabelo: use a estrutura deles e acrescente sempre as duas coisas.

`referencias/exemplo-vestido-camiseta.md`: vestido camiseta midi em preto, marrom e vermelho, com o pacote completo que foi aprovado.

`referencias/exemplo-vestido-tubinho-linho.md`: vestido tubinho de linho em preto, bege e terracota, com as imagens 1 e 2 completas. Os blocos de vídeo dele são antigos: use os PADRÕES ATUAIS de `blocos-flow.md`.

`referencias/exemplo-conjunto-pantalona.md`: conjunto de blusa e calça pantalona com laço, em azul-marinho, preto e vermelho, em que uma das cores tem outro modelo. Tem o Bloco B final aprovado, com as REGRAS de 3 itens (rosto, produto e cor). **Use este B como modelo** sempre que a peça tiver laço, blusa por fora ou uma cor de modelo diferente.
