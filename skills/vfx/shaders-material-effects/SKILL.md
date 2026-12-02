---
name: shaders-material-effects
description: Cria materiais procedurais, shaders e efeitos de superfície para render e tempo real, com atenção a custo e compatibilidade.
license: CC-BY-4.0
compatibility: Blender nodes, GLSL/HLSL e sistemas de material das engines; confirme o pipeline ativo.
metadata:
  version: "1.0.0"
  language: pt-BR
---
# Shaders e efeitos de material
## Quando usar
Use para dissolução, hologramas, toon shading, fresnel, emissivos, distorção, água estilizada e outline.
## Procedimento
1. Defina efeito, plataforma, render pipeline, transparência e orçamento.
2. Identifique entradas: UV, posição, normal, tempo, vertex color e textura.
3. Desenhe grafo ou shader em blocos pequenos e nomeados.
4. Implemente versão base opaca antes de transparência/refração.
5. Exponha parâmetros com ranges seguros.
6. Controle color space e precisão dos dados.
7. Teste bordas, ângulos rasantes, escalas e fundos.
8. Meça instruções, texture samples e overdraw.
9. Crie fallback quando a plataforma não suportar o efeito.
10. Documente dependências e limitações por engine.
## Regras
Shader de Blender não é automaticamente exportável para runtime. Transparência, refração e pós-processamento podem ser caros. Separe aparência de material da lógica de gameplay.
## QA
- [ ] Efeito correto em diferentes ângulos.
- [ ] Sem seams ou flicker.
- [ ] Parâmetros estáveis.
- [ ] Compatibilidade testada no pipeline alvo.
- [ ] Custo documentado.
## Referências
- https://docs.blender.org/manual/en/latest/render/shader_nodes/
- https://docs.unity3d.com/Manual/Shaders.html
- https://create.roblox.com/docs/parts/materials
