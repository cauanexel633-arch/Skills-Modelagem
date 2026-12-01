---
name: design-systems
description: Define tokens, componentes, padrões e documentação para manter interfaces consistentes entre telas e plataformas.
license: CC-BY-4.0
compatibility: Figma, Penpot, Storybook ou código de componentes.
metadata:
  version: "0.1.0"
  language: pt-BR
---

# Design systems

## Estrutura
1. Audite telas e padrões existentes.
2. Defina princípios visuais e regras de uso.
3. Crie tokens semânticos para cor, tipografia, espaçamento, bordas, elevação e movimento.
4. Separe tokens primitivos de tokens semânticos.
5. Crie componentes atômicos e compostos.
6. Defina variantes e estados interativos.
7. Documente comportamento, conteúdo, acessibilidade e responsividade.
8. Publique exemplos e processo de versionamento.

## Governança
Evite componentes genéricos com dezenas de propriedades sem propósito. Faça mudanças compatíveis quando possível; registre breaking changes. Não duplique token para resolver divergência sem entender a origem.

## QA
Consistência entre telas; tokens usados corretamente; componentes com estados; contraste e foco; exemplos atualizados.

## Referências
- https://m3.material.io/
- https://storybook.js.org/docs
- https://www.w3.org/TR/WCAG22/
