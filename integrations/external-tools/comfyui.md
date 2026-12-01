# ComfyUI — workflows generativos

Projeto: https://github.com/Comfy-Org/ComfyUI  
Documentação: https://docs.comfy.org  
Workflows: https://comfy.org/workflows

## Papel

ComfyUI é um motor visual baseado em grafo de nós para construir e executar workflows de geração e processamento de mídia. O projeto documenta suporte a imagens, edição, vídeo, áudio, visão e workflows 3D/modelos compatíveis. Oferece execução local, Desktop/Portable, Cloud e integração por API/MCP, conforme produto e configuração.

## Quando selecionar

- Gerar concept art, folhas de referência e variações.
- Fazer inpainting/outpainting, máscaras, segmentação, depth e upscale.
- Produzir mapas auxiliares e texturas quando houver workflow/modelo adequado.
- Experimentar workflows 3D compatíveis.
- Automatizar pipelines repetíveis pela API.

## Procedimento

1. Escolha execução local, cloud ou endpoint de API.
2. Verifique GPU/VRAM, RAM, Python/PyTorch, disco e versões recomendadas na instalação oficial.
3. Comece com workflow oficial compatível com a versão instalada.
4. Registre workflow JSON, versões de nós/modelos, parâmetros e seeds.
5. Revise origem, licença, dependências e código de custom nodes antes de instalar.
6. Execute uma entrada de teste e inspecione saída/metadados.
7. Exporte os resultados para o próximo estágio.

## Integração com Blender/Bender-3D

ComfyUI gera/processa conteúdo; Blender continua responsável pela inspeção e edição 3D. Use imagens como referências e mapas como texturas. Só trate uma saída como modelo 3D quando o workflow realmente exportar geometria em formato adequado. API/MCP exige endpoint e autenticação configurados pelo host; isso não significa que o Bender-3D já tenha essa conexão.

## Validação

- Dimensão, proporção, bit depth e espaço de cor.
- Alpha real, sem checkerboard falso.
- Artefatos, consistência entre vistas e fidelidade.
- Em mapas PBR: canal, orientação, espaço de cor e resolução.
- Em 3D: integridade do arquivo, escala, geometria, UV, materiais e topologia.

## Licenças e custos

O core é open-source, mas modelos, custom nodes, workflows, APIs de parceiros e serviços cloud podem ter licenças, custos e termos próprios. Verifique cada componente. Não publique credenciais nos workflows.

## Instalação

Siga https://docs.comfy.org/installation e confirme os requisitos atuais. Este guia não fixa comandos ou versões como universais.
