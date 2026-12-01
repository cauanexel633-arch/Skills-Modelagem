# Protocolo de operação direta do Bender-3D

Este arquivo mantém o caminho AGENT_PROTOCOL.md por compatibilidade. **Não use os agentes internos do plugin Bender-3D.** O trabalho deve ser coordenado pelo assistente/orquestrador e executado com ferramentas individuais do plugin.

## Fluxo obrigatório
1. Classifique o pedido e o entregável.
2. Consulte integrations/bender-3d/SKILL_ROUTING.md e selecione skills relevantes.
3. Leia as skills pelas URLs raw usando ler_pagina.
4. Consulte o guia nativo com consultar_habilidades para a área correspondente.
5. Planeje em etapas pequenas e reversíveis.
6. Execute diretamente as ferramentas individuais apropriadas do Bender-3D.
7. Renderize/visualize e inspecione o resultado.
8. Corrija usando novamente as ferramentas individuais e valide.
9. Relate somente ações e testes comprovados.

URL base: https://raw.githubusercontent.com/cauanexel633-arch/Skills-Modelagem/main/

## Ferramentas proibidas neste fluxo
Não delegue tarefas para o agente geral, agente de modelagem 3D, agente de revisão ou qualquer outro agente interno do plugin. Em particular, não use a ferramenta de execução de agente nem a ferramenta de revisão baseada em agente. Use as ferramentas específicas de cena, geometria, desenho, materiais, rigging, animação, render, inspeção e exportação conforme necessário e conforme realmente disponíveis.

## Entendimento e planejamento
- Identifique objetivo, estilo, referências, escala/unidades, formato e uso final.
- Se faltar requisito essencial, pergunte antes de executar.
- Defina critérios de aceite para forma, proporção, topologia, materiais, legibilidade, performance e formato.
- Antes de editar cena existente, inspecione cena e objetos afetados; preserve o trabalho existente.

## Execução segura
- Não invente nomes de ferramentas, APIs ou parâmetros.
- Inspecione IDs, nomes e estado dos objetos antes de editar.
- Use unidades e eixos explícitos; confirme convenções antes de converter coordenadas.
- Não apague, sobrescreva, publique ou exporte por cima de arquivos sem aprovação explícita quando houver risco de perda.
- Não execute scripts remotos sem inspecionar origem e conteúdo.

## Verificação
- Faça render ou preview sempre que possível.
- Inspecione silhueta, proporções, artefatos, materiais, iluminação e enquadramento.
- Para modelos, confira escala, geometria, normais, topologia, pivô/origem e organização.
- Para rig/animação, confira hierarquia, deformações e playback.
- Para 2D/UI, confira alinhamento, contraste, hierarquia e legibilidade.
- A revisão deve ser feita pelo próprio fluxo de inspeção e pelas ferramentas específicas, não por um agente automático.

## Entrega
Informe o que foi criado/alterado, ferramentas efetivamente usadas, verificações realizadas, limitações e localização do arquivo/cena se retornada. Nunca declare render, salvamento, exportação ou teste sem evidência.
