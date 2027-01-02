# provador-moda

Skill que gera o pacote de um vídeo de provador de moda feminina para Reels e TikTok.

**Você manda 5 fotos, nesta ordem** (se vierem mais, a skill decide qual é qual e avisa em uma linha):
1. Modelo
2. Peça na cor A
3. Peça na cor B
4. Peça na cor C
5. Cenário

**Você recebe:**
- 5 prompts de imagem para o Google Flow (Nano Banana, 9:16), em alta nitidez, com a modelo próxima da câmera, sem rosto e com a peça 100% fiel. O cabelo da modelo muda de cor e de formato, e ela usa um colar chamativo desde a Imagem 1, e as outras mantêm o mesmo
- 2 blocos de animação para o Flow, em texto simples (formato principal): o A tem o gancho do saquinho em 3 s e depois as demonstrações alternando as cores; o B só tem demonstrações, com 2 takes por cor (plano aberto e zoom) e movimentos próprios de cada tipo de peça. Grok (JSON) ou Muse só se você pedir

## Onde ficam os arquivos

- `.claude/skills/provador-moda/SKILL.md`: regras e passo a passo
- `.claude/skills/provador-moda/referencias/prompts-imagem.md`: modelos dos 5 prompts de imagem
- `.claude/skills/provador-moda/referencias/blocos-flow.md`: formato principal dos blocos A e B, com os padrões atuais aprovados (A no short estampado, B no vestido estampado) e os exemplos antigos
- `.claude/skills/provador-moda/referencias/movimentos-bloco-b.md`: movimentos do Bloco B para cada tipo de peça (vestido, calça, short, saia, blusa, conjunto, macacão)
- `.claude/skills/provador-moda/referencias/blocos-muse.md`: blocos para o Muse
- `.claude/skills/provador-moda/referencias/blocos-grok.md`: estrutura dos blocos A e B e a lista de demonstrações
- `.claude/skills/provador-moda/referencias/exemplo-vestido-tubinho-linho.md`: exemplo aprovado mais recente (vestido tubinho de linho)
- `.claude/skills/provador-moda/referencias/exemplo-vestido-camiseta.md`: exemplo aprovado (vestido)
- `.claude/skills/provador-moda/referencias/exemplo-conjunto-pantalona.md`: exemplo aprovado (conjunto com laço e uma cor de modelo diferente), com o Bloco B final
- Seção 7 do `SKILL.md`: lições dos testes, ou seja, os erros que já aconteceram no Flow e no Grok e como evitar
- `prompt-chat-novo.md`: as mesmas regras em um texto só, para colar em um chat sem a skill
- `provador-moda.zip`: a skill compactada, pronta para enviar no claude.ai

## Como usar

**Em qualquer chat do claude.ai:** baixe o `provador-moda.zip` e envie em Configurações → Capabilities → Skills.

**No Flow:** gere o vídeo no modo Veo → Ingredientes para vídeo. No Bloco A, anexe as imagens 1, 2, 4 e 5 (o Flow aceita só 4); no Bloco B, só as 3, 4 e 5.

**No Grok:** cole sempre as REGRAS ABSOLUTAS e o JSON juntos, no mesmo campo. No Bloco B, anexe só as imagens indicadas, nunca o último quadro do A.

**No Claude Code:** abra a sessão com este repositório escolhido. A skill carrega sozinha.

Quando a skill for ajustada, atualize o .zip e envie de novo no claude.ai.
