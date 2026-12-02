---
name: game-asset-pipeline
description: Coordena o fluxo completo de concept art até asset otimizado e integrado em Roblox, Unity, Unreal ou Godot.
license: CC-BY-4.0
compatibility: Blender, ferramentas 2D e engine de destino; valide cada formato e limite na documentação atual.
metadata:
  version: "1.0.0"
  language: pt-BR
---
# Pipeline de asset para jogos
## Quando usar
Use quando a entrega passa por conceito, modelagem, UV, textura, rig, VFX, exportação e integração em engine.
## Etapas e gates
1. **Brief:** finalidade, plataforma, estilo, escala, orçamento e critérios de aceite.
2. **Concept:** folhas de referência com vistas consistentes e decisões registradas.
3. **Blockout:** silhueta, dimensões, pivô e leitura em gameplay.
4. **Produção:** malha, retopo, UV, materiais, rig e animações conforme o asset.
5. **Otimização:** polígonos, materiais, texturas, LODs, colisores e dependências.
6. **Exportação:** preset versionado, formato confirmado e cópia-fonte preservada.
7. **Integração:** importar em cena de teste, configurar materiais, colisões e hierarquia.
8. **QA:** revisar visual, funcionamento, performance e consistência.
9. **Entrega:** fontes, exportados, preview, changelog e limitações.
## Gates de aprovação
Não avance do blockout sem aprovação de forma quando exigida. Não bakeie antes de validar high/low e UV. Não integre antes de validar escala, pivô e formato. Não publique ou sobrescreva sem autorização explícita.
## Handoff
Registre nome, versão, dimensões, escala, pivô, formato, polycount, materiais, texturas, rig/clips, dependências, destino testado e status QA.
## QA
- [ ] Brief atendido.
- [ ] Arquivo-fonte preservado.
- [ ] Exportação reimportada.
- [ ] Asset testado no contexto do jogo.
- [ ] Evidências e limitações registradas.
## Referências
- https://create.roblox.com/docs
- https://docs.unity3d.com/Manual/index.html
- https://dev.epicgames.com/documentation/en-us/unreal-engine
- https://docs.godotengine.org/en/stable/
- https://www.khronos.org/gltf/
