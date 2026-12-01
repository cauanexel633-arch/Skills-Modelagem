# Workflow: Blender para engine de jogos

## Escopo
Pipeline genérico; os requisitos exatos variam entre Roblox, Unity, Unreal, Godot e aplicações web.

## Etapas
1. Defina escala, orientação, pivô, orçamento de geometria, LODs e colisões.
2. Modele e organize objetos por função.
3. Crie UVs e materiais com limites de textura compatíveis com o destino.
4. Aplique/valide transformações conforme convenção do engine.
5. Separe malhas renderizáveis de colisores.
6. Nomeie assets e materiais de forma previsível.
7. Exporte em formato suportado (por exemplo glTF/GLB ou FBX; confirme suporte e limitações do destino).
8. Importe em projeto de teste e confira escala, eixos, normais, materiais e animações.
9. Compare render no Blender e no engine; corrija discrepâncias.
10. Registre preset de exportação e versão da ferramenta.

## Roblox
Consulte a documentação oficial atual antes de definir formato, limites de importação, colisões e configuração de rig: https://create.roblox.com/docs

## QA
Nunca considere a exportação concluída apenas porque o arquivo foi gerado. Reimporte no destino e teste em contexto.
