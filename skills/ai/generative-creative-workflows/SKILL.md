---
name: generative-creative-workflows
description: Planeja workflows generativos de IA para criar, editar e transformar imagens, texturas, vídeos e assets 3D com validação humana.
license: CC-BY-4.0
compatibility: ComfyUI e serviços/modelos conectados; confirme hardware, API, licença, termos e disponibilidade.
metadata:
  version: "1.0.0"
  language: pt-BR
---
# Workflows generativos para criação
## Quando usar
Use quando IA integrar pipeline 2D/3D: concept art, variações, inpainting, sprites, texturas, vídeo ou geração 3D.
## Antes de executar
1. Defina entregável e formato verificável.
2. Escolha execução local/cloud considerando GPU, VRAM, RAM, latência e custo.
3. Verifique licença do modelo, dataset, API e uso comercial.
4. Inspecione custom nodes, scripts e dependências antes de instalar.
5. Nunca inclua tokens em prompts, workflows ou logs.
## Pipeline
1. Converta briefing em prompt estruturado: assunto, composição, estilo, câmera, iluminação e restrições.
2. Gere amostras pequenas e compare consistência.
3. Registre modelo, versão, seed, parâmetros e workflow.
4. Faça curadoria e correção manual.
5. Em imagens, confira anatomia, texto, perspectiva, bordas e alpha.
6. Em texturas, confira escala, seams, tileability, mapas e color space.
7. Em 3D, confira topologia, espessura, partes desconectadas, UV, normais e rig.
8. Integre ao DCC e revise sob iluminação/câmera reais.
9. Exporte no formato do destino.
10. Registre conteúdo gerado e correções manuais.
## Regras
IA não substitui QA nem direção de arte. Não presuma suporte de formato/API. Não use referências sem direito/autorização. Prompt não garante geometria ou consistência entre vistas.
## QA
- [ ] Modelo e termos registrados.
- [ ] Resultado corrigido e revisado.
- [ ] Formato e dimensões conferidos.
- [ ] Consistência avaliada.
- [ ] Licença compatível com o uso pretendido.
## Referências
- https://github.com/Comfy-Org/ComfyUI
- https://agentskills.io/
