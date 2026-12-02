---
name: pixel-art
description: Cria sprites, tilesets, ícones e animações pixel art com grade, paleta limitada e leitura em baixa resolução.
license: CC-BY-4.0
compatibility: Pixel Studio, Aseprite, LibreSprite, Krita ou editor raster com controle de pixels.
metadata:
  version: "1.0.0"
  language: pt-BR
---
# Pixel art
## Quando usar
Use para sprites de jogos, tilesets, ícones, retratos, efeitos 2D e UI pixelada.
## Procedimento
1. Defina resolução nativa, escala de exibição e tamanho da célula.
2. Escolha paleta limitada com rampas de sombra e luz.
3. Faça silhueta em uma cor antes de adicionar detalhes.
4. Agrupe pixels em clusters intencionais; evite ruído e dithering excessivo.
5. Controle outline e espessura do contorno.
6. Mantenha perspectiva e escala coerentes entre assets.
7. Para tilesets, defina bordas, cantos, transições e autotiling.
8. Para animação, mantenha pivô, bounding box e timing consistentes.
9. Teste no tamanho nativo e no fundo real do jogo.
10. Exporte PNG com alpha e spritesheet/JSON no formato exigido pelo runtime.
## QA
- [ ] Grade e resolução corretas.
- [ ] Paleta consistente.
- [ ] Silhueta legível em 1x.
- [ ] Sem pixels isolados acidentais.
- [ ] Tiles conectam sem seams.
- [ ] Animação sem jitter involuntário.
## Referências
- https://github.com/aseprite/aseprite
- https://github.com/LibreSprite/LibreSprite
- https://github.com/alanfrigo/pixel-studio
