---
name: blender-core
description: Skill base para planejar, criar, editar, automatizar e revisar cenas e assets no Blender por interface, Python ou MCP.
license: CC-BY-4.0
compatibility: Blender 4.x/5.x; confirme a versão e adapte a API antes de executar scripts.
metadata:
  version: "0.1.0"
  language: pt-BR
---

# Blender Core

## Acionamento
Use para qualquer tarefa de cena, objeto, mesh, material, animação, render, script bpy, arquivo .blend ou asset 3D. Encaminhe para skills especializadas quando necessário.

## Diagnóstico inicial
1. Descubra versão do Blender, sistema operacional e se há sessão aberta.
2. Identifique backend disponível: interface, Python Console, CLI headless ou MCP.
3. Verifique arquivo ativo, cena, objetos, coleções, unidades e câmera.
4. Não presuma que um operador de contexto funcione em background; prefira API de dados quando possível.
5. Faça backup antes de operações destrutivas.

## Convenções
- Nomes claros e consistentes para objetos, coleções, materiais e ações.
- Organize a cena em coleções por função.
- Aplique transformações quando o pipeline exigir, não indiscriminadamente.
- Defina escala/unidades de acordo com o destino.
- Use modificadores não destrutivos quando forem úteis.
- Evite dependências externas sem necessidade.

## Ciclo de trabalho
1. Brief: finalidade, estilo, referência, câmera, escala, orçamento de polígonos, destino.
2. Blockout: volumes primários, silhueta e proporções.
3. Forma: topologia, detalhes, bevels ou escultura.
4. Lookdev: UV, materiais, iluminação e câmera.
5. Produção: rig, animação, efeitos ou variações.
6. QA: geometria, normais, escala, UV, materiais, nomes e dependências.
7. Entrega: salvar .blend, exportar formatos e documentar configurações.

## Automação bpy
- Consulte a API da versão instalada.
- Prefira operações idempotentes e funções pequenas.
- Não dependa de seleção/contexto implícitos sem verificar.
- Capture logs e valide arquivos exportados.
- Em headless, use saída de erro não-zero quando o script falhar.

## Uso de MCP
MCP é uma opção de controle, não requisito. Descubra ferramentas e schemas reais antes de chamar. Não invente nomes de ferramentas. Inspecione o estado após cada mutação relevante.

## Critérios de aceite
A cena abre; assets estão organizados; câmera e iluminação correspondem ao objetivo; não há objetos acidentais; arquivos de saída existem; exportações são reimportáveis quando aplicável.

## Referências
- https://docs.blender.org/manual/en/latest/
- https://docs.blender.org/api/current/
- https://agentskills.io/
