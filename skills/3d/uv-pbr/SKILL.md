---
name: uv-pbr
description: Prepara UVs, texturas e materiais PBR para assets 3D de render ou tempo real.
license: CC-BY-4.0
compatibility: Blender e ferramentas PBR; confira convenções do engine de destino.
metadata:
  version: "0.1.0"
  language: pt-BR
---

# UV e materiais PBR

## Preparação
Defina destino (render ou engine), resolução, número de materiais, canais, texel density e orçamento de memória.

## UV workflow
1. Aplique ou confirme escala conforme o pipeline.
2. Identifique costuras em áreas discretas e de baixa deformação.
3. Marque seams e faça unwrap.
4. Corrija stretching e sobreposição não intencional.
5. Empacote ilhas com margem suficiente para mipmaps e padding.
6. Mantenha escala texel consistente entre peças equivalentes.
7. Use UDIM apenas quando o pipeline suportar.

## Materiais PBR
- Base Color: cor sem iluminação embutida.
- Metallic: fração metálica.
- Roughness: microaspereza.
- Normal: detalhe de orientação de superfície.
- AO: oclusão ambiente, use com moderação.
- Em pipelines metallic-roughness, confirme canais e convenções do destino.

## Texturas
Use nomes previsíveis: asset_basecolor, asset_roughness, asset_metallic, asset_normal. Registre resolução, bit depth, color space e origem. Dados como roughness/normal não devem ser tratados como cor sRGB.

## QA
- Checker de UV sem distorção extrema.
- Sem seams visíveis inesperadas.
- Padding adequado.
- Normal map no formato esperado.
- Materiais visualmente consistentes sob iluminação neutra e ambiente.
- Teste de importação no engine de destino.

## Referências
- https://docs.blender.org/manual/en/latest/modeling/meshes/uv/
- https://docs.blender.org/manual/en/latest/render/shader_nodes/shader/principled.html
- https://www.khronos.org/gltf/
