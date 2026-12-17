# provador-moda

Skill que gera o pacote de um vídeo de provador de moda feminina para Reels e TikTok.

**Você manda 5 fotos, nesta ordem:**
1. Modelo
2. Peça na cor A
3. Peça na cor B
4. Peça na cor C
5. Cenário

**Você recebe:**
- 5 prompts de imagem para o Google Flow (Nano Banana, 9:16), sem rosto e com a peça 100% fiel
- 2 blocos JSON de animação para o Grok: o A tem o gancho do saquinho em 3 s e depois as demonstrações; o B só tem demonstrações

## Onde ficam os arquivos

- `.claude/skills/provador-moda/SKILL.md`: regras e passo a passo
- `.claude/skills/provador-moda/referencias/prompts-imagem.md`: modelos dos 5 prompts de imagem
- `.claude/skills/provador-moda/referencias/blocos-grok.md`: estrutura dos blocos A e B e a lista de demonstrações
- `.claude/skills/provador-moda/referencias/exemplo-vestido-camiseta.md`: exemplo aprovado
- `.claude/skills/provador-moda/referencias/exemplo-regata-alca-elastico.md`: exemplo da regata com alça de elástico
- `provador-moda.zip`: a skill compactada, pronta para enviar no claude.ai

## Como usar

**Em qualquer chat do claude.ai:** baixe o `provador-moda.zip` e envie em Configurações → Capabilities → Skills.

**No Claude Code:** abra a sessão com este repositório escolhido. A skill carrega sozinha.

Quando a skill for ajustada, atualize o .zip e envie de novo no claude.ai.
