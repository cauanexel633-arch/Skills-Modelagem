# Fluxo Bender-3D sem agentes internos

## Antes de cada tarefa
0. Se a tarefa exigir geração IA, assets 3D externos, pixel art, UI Unity ou pesquisa de pipeline, consulte primeiro integrations/external-tools/README.md e o guia específico. Confirme que a ferramenta está disponível antes de prometer execução.
1. Determine a área: modelagem 3D, impressão 3D, animação, desenho 2D, pixel art, VFX, interface ou áudio.
2. Abra SKILL_ROUTING.md e identifique as skills relevantes.
3. Leia cada skill selecionada no GitHub Raw, por exemplo:
   https://raw.githubusercontent.com/cauanexel633-arch/Skills-Modelagem/main/skills/3d/modeling/SKILL.md
4. Consulte as habilidades nativas usando consultar_habilidades com a área correta.
5. Faça um plano curto com etapas, dependências e critérios de aceite.

## Durante a execução
- Chame diretamente ferramentas individuais do plugin para inspecionar cena, criar/editar objetos, ajustar materiais, desenhar, animar, renderizar e exportar.
- Não chame ferramentas de agente ou de revisão autônoma.
- Inspecione os resultados intermediários antes de continuar.
- Preserve objetos e arquivos não relacionados ao pedido.
- Solicite autorização para exclusões, substituições e sobrescritas arriscadas.

## Depois da execução
- Gere render/preview quando aplicável.
- Inspecione visual e tecnicamente com as ferramentas individuais.
- Faça correções específicas e repita a verificação.
- Registre o que realmente foi feito e o que ficou pendente.

## Mapeamento de área para guia nativo
- Modelagem: modelagem3d
- Impressão 3D: impressao3d
- Animação: animacao3d
- Desenho: desenho2d
- Pixel art: pixelart
- Efeitos visuais: vfx
- Interface: interface
- Áudio: audio

## Uso de ferramentas externas
- ComfyUI: consultar integrations/external-tools/comfyui.md; não assumir que workflow de imagem produz malha 3D.
- Meshy: consultar integrations/external-tools/meshy.md; validar licença/plano e fazer QA da malha no Blender.
- Pixel Studio: consultar integrations/external-tools/pixel-studio.md; validar pixel grid, alpha e spritesheet.
- UIEffect: consultar integrations/external-tools/uieffect.md; somente para Unity UI.
- Catálogo CG/VFX: consultar integrations/external-tools/awesome-cg-vfx-pipeline.md e avaliar cada projeto antes de adotar.

Se a área ou ferramenta não estiver disponível, informe isso claramente e não simule a execução.
