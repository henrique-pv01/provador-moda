# provador-moda

Skill que gera o pacote de um vídeo de provador de moda feminina para Reels e TikTok.

**Você manda 5 fotos, nesta ordem** (se vierem mais, a skill decide qual é qual e avisa em uma linha):
1. Modelo
2. Peça na cor A
3. Peça na cor B
4. Peça na cor C
5. Cenário

**Você recebe:**
- 7 prompts de imagem para o Google Flow (Nano Banana, 9:16), sem rosto e com a peça 100% fiel:
  - imagens 1 a 4 (gancho): só as mãos; na 1 as 3 cores ainda estão no saquinho, na 2 estão abertas na mão, na 3 sobram 2 e na 4 sobra 1
  - imagens 5, 6 e 7 (demonstrações): ela vestindo cada cor, em plano fechado de corpo inteiro, com os móveis do tamanho real ao lado dela
- 2 blocos JSON de animação para o Grok: o A tem o gancho (o saquinho sai e as peças caem uma por vez) e depois as demonstrações; o B só tem demonstrações

## Onde ficam os arquivos

- `.claude/skills/provador-moda/SKILL.md`: regras e passo a passo
- `.claude/skills/provador-moda/referencias/prompts-imagem.md`: modelos dos 5 prompts de imagem
- `.claude/skills/provador-moda/referencias/blocos-grok.md`: estrutura dos blocos A e B e a lista de demonstrações
- `.claude/skills/provador-moda/referencias/enquadramento/`: as 3 imagens de enquadramento aprovadas (demonstração, gancho com o saquinho e gancho com as peças na mão)
- `.claude/skills/provador-moda/referencias/exemplo-vestido-camiseta.md`: exemplo aprovado no formato antigo do gancho (vestido)
- `.claude/skills/provador-moda/referencias/exemplo-conjunto-pantalona.md`: exemplo aprovado no formato antigo do gancho (conjunto com laço e uma cor de modelo diferente), com o Bloco B final
- Seção 7 do `SKILL.md`: lições dos testes, ou seja, os erros que já aconteceram no Flow e no Grok e como evitar
- `provador-moda.zip`: a skill compactada, pronta para enviar no claude.ai

## Como usar

**Em qualquer chat do claude.ai:** baixe o `provador-moda.zip` e envie em Configurações → Capabilities → Skills.

**No Grok:** cole sempre as REGRAS ABSOLUTAS e o JSON juntos, no mesmo campo. No Bloco B, anexe só as imagens indicadas, nunca o último quadro do A.

**No Claude Code:** abra a sessão com este repositório escolhido. A skill carrega sozinha.

Quando a skill for ajustada, atualize o .zip e envie de novo no claude.ai.
