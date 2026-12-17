---
name: provador-moda
description: Cria o pacote completo de um vídeo de provador de moda feminina para Reels/TikTok, a partir de 5 fotos (modelo, 3 cores da peça e cenário). Entrega 5 prompts de imagem para o Nano Banana (Google Flow), sem rosto e com a peça 100% fiel, e 2 blocos JSON de animação para o Grok (A com gancho do saquinho + demonstrações, B só demonstrações). Use quando a pessoa mandar fotos de roupa, de modelo e de cenário, ou pedir "prompts do provador", "vídeo da peça", "blocos do Grok", "faz esse produto".
---

# Skill: provador-moda

## 1. O que faz

A pessoa manda 5 fotos e você devolve:
1. **5 prompts de imagem** (em inglês) para o Flow, modelo 🍌 Nano Banana, 9:16.
2. **2 blocos JSON de animação** (em português) para o Grok, de 10 s cada.

Você não gera imagem nem vídeo e não escreve narração, porque a pessoa grava a narração por fora. Converse em português simples.

## 2. Entrada (ordem fixa das fotos)

| Foto | O que é | Uso |
|---|---|---|
| 1 | Modelo de referência | corpo, pele, cabelo e mãos (o rosto nunca aparece) |
| 2 | Peça na cor A | produto |
| 3 | Peça na cor B | produto |
| 4 | Peça na cor C | produto |
| 5 | Cenário (quarto) | lugar, luz e móveis |

- Se faltar foto ou a ordem estiver confusa, faça **uma** pergunta curta. Fora isso, não pergunte nada: decida e declare a decisão em uma linha.
- As fotos de produto costumam ser prints de loja, com outra modelo e com a interface do app. O prompt sempre manda copiar **só a peça**.

## 3. Passo a passo

### Passo 1. Ler a peça
Anote: tipo (vestido, calça, conjunto, blusa, short, macacão), tecido aparente, gola ou decote, manga ou alça, cintura (elástico, cordão, cinto), bolsos, fendas, zíper, botões, babados, estampa, comprimento exato da barra e as 3 cores com nome preciso ("marrom chocolate", "vermelho vivo").

### Passo 2. Completar o look
- **Conjunto ou peça inteira** (vestido, macacão): não acrescente roupa.
- **Só parte de cima:** escolha uma parte de baixo neutra que combine com as 3 cores (por exemplo, calça pantalona preta ou legging preta).
- **Só parte de baixo:** use em cima um body ou uma regata branca canelada justa, como nos vídeos de referência.
- **Acessórios:** relógio dourado e pulseira dourada fina. Acrescente colar fino dourado só se o decote pedir.
- **Calçado:** tênis branco para peça casual; sandália nude de tiras finas para peça social ou elegante.
- **O look complementar é o mesmo nas 5 imagens.**
- Declare em uma linha: `Look: … | Calçado: … | Acessórios: …`

### Passo 3. Distribuir as cores
- **Cor que ela veste no gancho:** a mais neutra ou escura (geralmente preto).
- **Cor que vai no saquinho:** a mais viva. É a peça que ela tira, abre e mostra.
- Imagens 3, 4 e 5: uma cor em cada, cada uma com uma demonstração diferente.

### Passo 4. Escrever os 5 prompts de imagem
Use os modelos de `referencias/prompts-imagem.md`.
1. **Gancho:** vestindo a cor do gancho, segurando o saquinho fechado com **1 peça só** dobrada dentro (a cor do saquinho).
2. **Peça aberta:** ainda com a cor do gancho, segurando a peça do saquinho aberta, de frente para a lente. O saquinho vazio fica na cama ou num móvel do lado.
3, 4 e 5. **Vestida em cada cor**, de corpo inteiro, cada uma com uma pose que mostra um detalhe (bolso, fenda, cordão, manga…).

### Passo 5. Escrever os blocos do Grok
Use os modelos de `referencias/blocos-grok.md`. As **REGRAS ABSOLUTAS** ficam **dentro do mesmo bloco de código do JSON**, logo antes dele, para a pessoa copiar tudo de uma vez e colar no Grok. Nunca entregue as regras num bloco separado.

### Passo 6. Conferir (seção 6) e entregar (seção 5)

## 4. Regras que não mudam (aprovadas em teste)

### 4.1 Rosto
- **O rosto nunca aparece:** nem na imagem, nem no vídeo, nem em reflexo de espelho. A borda de cima do quadro corta no queixo.
- Nunca escreva nome de pessoa no prompt. Use sempre "the woman".

### 4.2 Câmera das imagens
- **Gancho (imagens 1 e 2):** tripé na altura do peito, a cerca de 1,8 m, lente 26 mm. Quadro do queixo até o meio da canela, com um pouco de cenário de cada lado.
- **Demonstrações (imagens 3 a 5):** tripé na altura da cintura, a cerca de 2,3 m. Quadro do queixo até os pés, com uma faixa de chão embaixo.
- **Não use plano aberto demais** (3,5 m, modelo ocupando 65% do quadro). Foi testado e ficou ruim: a modelo some no cenário.

### 4.3 Produto 100% fiel
Em todo prompt entra o bloco **THE DRESS / THE PIECE**, com a peça descrita item por item: tecido, gola, manga, silhueta, bolsos, fendas, barra e a lista do que **não** existe nela (estampa, cinto, botões, zíper…). Em cada imagem, diga qual foto de referência tem a cor exata.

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

### 4.6 Peça sem erro: forma, cor e estampa travadas (vale para TODA peça)
Erro real de teste: a regata era lisa e reta, e o Grok inventou uma costura na cintura e um babado (peplum) na barra, porque o texto dizia "leve evasê" e "barra balançando". A IA completa o que o texto sugere. Por isso:
- **Descreva a forma pela geometria, nunca por palavras que lembrem outra peça.** Proibido usar evasê, rodado, godê, soltinho, *flare*, *flowy* ou "barra balançando", a não ser que a peça tenha de verdade esse corte. Escreva assim: "peça única, laterais retas da cava até a barra, alargando só o necessário para o quadril".
- **Mapeie as costuras.** Diga quais existem e escreva "sem nenhuma costura horizontal" (ou "a única costura horizontal é …"). Diga também qual é o **único** franzido, a única prega e o único recorte.
- **A lista do que NÃO tem é obrigatória e inclui as invenções típicas da IA para aquele tipo de peça:**
  - **Blusa ou regata:** peplum, babado, costura na cintura, camadas, manga, bolso.
  - **Vestido:** costura na cintura, cinto, babado, fenda a mais, saia rodada.
  - **Calça ou short:** pregas, cinto, barra dobrada, bolso a mais, rasgos.
  - **Saia:** camadas, babado, fenda a mais.
  - **Conjunto:** trocar as partes, mudar o comprimento de uma delas.
- **Estampa:** descreva o desenho, a escala, as cores da estampa e a cor de fundo. Escreva "a estampa não muda de desenho, de tamanho, de cor nem de posição, e não vira lisa".
- **Cor:** diga o nome preciso e a imagem de referência ("vermelho vivo profundo, exatamente como na imagem 3"). Escreva "sem mudar o tom".
- **No Grok:** a regra 1 das REGRAS ABSOLUTAS é sempre **FORMA TRAVADA**, e o JSON tem o campo `"forma_travada"`. Em cada take, o campo "veste" diz "igual à imagem X". Os movimentos não podem pedir que a peça abra, rode ou balance, a menos que ela seja assim na foto.
- **Peça de cima ou de baixo:** entra a regra "MESMO TAMANHO DAS IMAGENS" com a altura exata da barra, e a peça nunca vira vestido nem túnica.

## 5. Formato da entrega (curto, sem explicação longa)

```
Peça: [tipo, detalhes] | Cores: A, B, C
Look: … | Calçado: … | Acessórios: …
Gancho: veste [cor] · saquinho com [cor]

No Flow: 🍌 Nano Banana · 9:16 · anexar sempre: 1 modelo, 2 cor A, 3 cor B, 4 cor C, 5 cenário. Gere 1 resultado por prompt.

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

## BLOCO A (Grok). Anexar nesta ordem: imagem 1 PRIMEIRO, depois 2, 3, 4, 5
```
[REGRAS ABSOLUTAS + JSON no mesmo bloco de código]
```

## BLOCO B (Grok). Anexar nesta ordem: imagem 3 PRIMEIRO, depois 4 (não use o último quadro do A nem a imagem 5)
```
[REGRAS ABSOLUTAS + JSON no mesmo bloco de código]
```
```

Para economizar crédito: nada de explicar as regras, nada de repetir o que já foi dito. Depois da entrega, só uma linha: "Gere a Imagem 1 primeiro e me avise se o enquadramento ficou bom."

## 6. Autochecagem

- [ ] Nenhuma palavra de forma que a peça não tem (evasê, rodado, flare, "barra balançando")? Costuras mapeadas? A lista do que NÃO tem inclui as invenções típicas daquele tipo de peça (seção 4.6)?
- [ ] A regra 1 do Grok é FORMA TRAVADA e o JSON tem `"forma_travada"`?

- [ ] As fotos foram lidas na ordem: 1 modelo, 2 a 4 cores, 5 cenário?
- [ ] O look complementar, o calçado e os acessórios são iguais nas 5 imagens?
- [ ] O saquinho tem **1 peça só**?
- [ ] Todo prompt tem FACE OUT OF FRAME e a borda do quadro cortando no queixo?
- [ ] Todo prompt tem o bloco da peça completo, com a lista do que ela **não** tem?
- [ ] A câmera do gancho está a 1,8 m e a das demonstrações a 2,3 m, e nunca em plano aberto demais?
- [ ] No vídeo, o gancho cabe em 3 s e os cortes são de 1 a 1,5 s, alternando cor e plano?
- [ ] A câmera do vídeo está travada, só com zoom, e não há nenhum take parado?
- [ ] As REGRAS ABSOLUTAS estão antes de cada JSON, **no mesmo bloco de código** que ele?
- [ ] O A começa igual à imagem 1, com a roupa da cor do gancho até os 3 s, e todo take tem o campo "veste"?
- [ ] O B começa na imagem 3 (nunca no último quadro do A), fica só de frente ou de lado (sem costas, sem giro, sem passo na direção da câmera) e tem a regra "MESMO TAMANHO DAS IMAGENS 3 E 4"?
- [ ] Se a peça é só de cima ou só de baixo, a regra 3 trava o comprimento e o look complementar (nunca vira vestido)?
- [ ] As demonstrações usam os detalhes reais desta peça (veja a biblioteca em `referencias/blocos-grok.md`)?

## 7. Exemplo aprovado

`referencias/exemplo-vestido-camiseta.md`: vestido camiseta midi em preto, marrom e vermelho, com o pacote completo que foi aprovado.

`referencias/exemplo-regata-alca-elastico.md`: regata com alça de elástico franzida em vermelho, verde-sálvia e marrom (só parte de cima, com calça jeans), já com as REGRAS ABSOLUTAS no mesmo bloco de código do JSON.
