# Skills-Modelagem

> Biblioteca aberta e modular de habilidades, tutoriais, referências e pipelines para criação 3D, arte 2D, UI/UX, VFX e workflows generativos.

[Catálogo de skills](CATALOG.md) · [Contribuição](CONTRIBUTING.md) · [Fontes](REFERENCES.md) · [Bender-3D](integrations/bender-3d/README.md) · [Ferramentas externas](integrations/external-tools/README.md)

## O que existe aqui

- **3D:** Blender, hard-surface, escultura, retopologia, UV/PBR, rigging, animação, Geometry Nodes, iluminação, render e otimização.
- **2D:** ilustração, concept art, vetores, pixel art, storyboard e animação quadro a quadro.
- **UI/UX:** interface, design systems, arquitetura da informação, prototipagem e acessibilidade.
- **VFX:** partículas, impactos, trails, shaders e efeitos de materiais.
- **IA criativa:** workflows generativos para imagens, texturas, vídeo e assets 3D.
- **Pipelines:** handoff e integração de assets em Roblox, Unity, Unreal, Godot e web.

## Comece aqui

1. Leia [AGENTS.md](AGENTS.md) para regras de uso e roteamento.
2. Consulte [CATALOG.md](CATALOG.md) e escolha a skill relevante.
3. Para Blender/Bender-3D, siga [o guia de integração](integrations/bender-3d/README.md) e use ferramentas individuais do plugin.
4. Para ferramentas externas, leia [Integrações externas](integrations/external-tools/README.md).
5. Use [templates/SKILL_TEMPLATE.md](templates/SKILL_TEMPLATE.md) para criar novas skills.
6. Confira [REFERENCES.md](REFERENCES.md) e documentação oficial antes de tarefas dependentes de versão.

## Estrutura

```text
skills/        Skills independentes em SKILL.md
tutorials/     Guias passo a passo e fundamentos
references/    Documentação e fontes
workflows/     Receitas completas que combinam skills
templates/     Modelos de skills, tutoriais e auditorias
schemas/       Esquemas e índices
integrations/  Protocolos para ferramentas e agentes
```

## Compatibilidade

O formato segue Agent Skills: diretório por habilidade, frontmatter YAML e instruções claras. As skills são portáveis; ferramentas específicas são opcionais. Valide o ambiente, versão, APIs e permissões antes de executar.

## Qualidade e segurança

- Diferencie fatos documentados, recomendações e hipóteses.
- Registre versões quando forem relevantes.
- Nunca alegue que algo foi testado sem executar o teste.
- Inspecione scripts, custom nodes, plugins e workflows antes de executar.
- Não inclua credenciais, tokens, dados pessoais ou arquivos proprietários.
- Respeite licenças e mantenha atribuição; o projeto cria conteúdo original e referencia materiais externos em vez de copiá-los.

## Licença

Conteúdo original: CC BY 4.0, salvo indicação diferente. Código de exemplo: MIT, salvo indicação diferente. Materiais externos permanecem sob suas licenças originais. Consulte [LICENSE](LICENSE).
