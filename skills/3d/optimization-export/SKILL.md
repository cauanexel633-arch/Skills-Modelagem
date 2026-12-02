---
name: optimization-export
description: Otimiza e exporta modelos 3D para jogos, web e aplicações em tempo real, verificando escala, pivôs, malha, materiais e formatos.
license: CC-BY-4.0
compatibility: Blender e engine de destino; confirme limites e formatos na documentação atual.
metadata:
  version: "1.0.0"
  language: pt-BR
---
# Otimização e exportação 3D
## Quando usar
Use para assets game-ready e exportação para Roblox, Unity, Unreal, Godot ou web.
## Procedimento
1. Confirme plataforma, formato, escala, eixos, pivô, orçamento de geometria e texturas.
2. Remova objetos, faces internas, materiais e dados não utilizados.
3. Separe malha visual, colisores e locators/sockets.
4. Gere LODs quando distância e plataforma justificarem.
5. Reduza materiais/draw calls sem degradar a leitura.
6. Otimize UVs, resolução, compressão e número de mapas.
7. Aplique transformações conforme convenção do destino.
8. Exporte com preset documentado; não confie em defaults silenciosos.
9. Reimporte em projeto de teste.
10. Compare escala, orientação, normais, materiais, animações e colisões.
## Regras
Polycount isolado não mede performance: considere materiais, transparência, sombras, overdraw e draw calls. Preserve o arquivo-fonte e gere cópia otimizada. Não declare compatibilidade sem teste.
## QA
- [ ] Escala, eixos e pivô corretos.
- [ ] Dependências e texturas incluídas.
- [ ] Materiais mapeados.
- [ ] Importação e aparência verificadas no destino.
## Referências
- https://docs.blender.org/manual/en/latest/files/import_export/
- https://www.khronos.org/gltf/
- https://create.roblox.com/docs
