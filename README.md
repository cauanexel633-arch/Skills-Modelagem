# Skills-Modelagem

> Base de conhecimento aberta e modular para skills, tutoriais, referências e pipelines de criação 3D, arte 2D e interfaces — para artistas, desenvolvedores e agentes de IA.

[Português](README.md) · [Contributing](CONTRIBUTING.md) · [Catálogo de skills](CATALOG.md) · [Fontes](REFERENCES.md) · [Integração Bender-3D](integrations/bender-3d/README.md) · [Ferramentas externas](integrations/external-tools/README.md)

## Objetivo

Organizar conhecimento acionável, verificável e reutilizável. Cada skill deve ensinar uma tarefa de ponta a ponta, explicar decisões, listar ferramentas e critérios de qualidade, e apontar documentação confiável. O projeto não redistribui skills de terceiros sem autorização: registra referências e cria material original com atribuição.

## Áreas

- **3D:** Blender, modelagem hard-surface e orgânica, escultura, retopologia, UV, materiais PBR, texturização, rigging, animação, iluminação, render, Geometry Nodes, otimização e exportação.
- **2D:** desenho, pintura digital, concept art, ilustração, arte vetorial, edição raster, storyboard, quadrinhos e animação 2D.
- **UI/UX:** pesquisa, arquitetura da informação, wireframes, layout, tipografia, cor, design systems, componentes, prototipagem, responsividade e acessibilidade.
- **Pipelines:** Blender para Roblox/Unity/Unreal/Godot/web, arte para jogos e handoff de UI para implementação.
- **Agentes:** roteamento de tarefas, uso de ferramentas/MCP, planejamento, execução, revisão e QA.

## Comece aqui

1. Leia [AGENTS.md](AGENTS.md) para instruções de uso por agentes.
2. Consulte [CATALOG.md](CATALOG.md) para localizar uma skill.
3. Para usar com o plugin Bender-3D, siga [o guia de integração](integrations/bender-3d/README.md) e o fluxo de ferramentas individuais.
4. Para pipelines generativos, assets 3D, pixel art, UI Unity e descoberta de ferramentas CG/VFX, consulte [Integrações externas](integrations/external-tools/README.md).
4. Use [templates/SKILL_TEMPLATE.md](templates/SKILL_TEMPLATE.md) ao criar uma habilidade.
5. Confira [REFERENCES.md](REFERENCES.md) e os links oficiais antes de executar tarefas dependentes de versão.
6. Siga [CONTRIBUTING.md](CONTRIBUTING.md) para contribuir.

## Estrutura

```text
skills/       Skills independentes no formato SKILL.md
tutorials/    Guias passo a passo e fundamentos
references/  Documentação oficial, padrões e projetos externos
workflows/    Receitas completas que combinam skills
templates/   Modelos de skills, tutoriais e auditorias
schemas/     Esquemas de metadados e índices
integrations/ Protocolos para conectar agentes e ferramentas
```

## Compatibilidade

O formato segue a convenção Agent Skills (diretório por habilidade com SKILL.md, frontmatter YAML e instruções claras). As skills são portáveis; ferramentas específicas são declaradas como opcionais. Não presuma que um agente tenha Blender, MCP, plugins ou acesso à internet: valide o ambiente antes.

## Qualidade e segurança

- Diferencie fatos documentados, recomendações e hipóteses.
- Registre versão do software e data de verificação quando forem relevantes.
- Nunca alegue que um script foi testado sem executar o teste.
- Não execute scripts baixados sem inspecionar origem, licença e conteúdo.
- Não inclua credenciais, tokens, dados pessoais ou arquivos proprietários.
- Respeite licenças e mantenha atribuição às fontes.

## Licença

Conteúdo original deste repositório: CC BY 4.0, salvo indicação diferente em arquivos específicos. Código de exemplo: MIT, salvo indicação diferente. Materiais externos permanecem sob suas licenças originais. Consulte [LICENSE](LICENSE).
