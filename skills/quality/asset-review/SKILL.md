---
name: asset-review
description: Audita assets 2D, 3D e interfaces antes da entrega, procurando defeitos, incompatibilidades e itens ausentes.
license: CC-BY-4.0
compatibility: Qualquer DCC, engine ou ferramenta de design com meios de inspecionar o resultado.
metadata:
  version: "0.1.0"
  language: pt-BR
---

# Revisão e QA de assets

## Regras
A revisão deve ser baseada em evidências. Registre defeito, severidade, reprodução e recomendação. Não altere arquivos durante uma auditoria somente leitura.

## 3D
- Silhueta, escala, pivô e orientação.
- Normais, geometria não-manifold, faces duplicadas e interseções.
- Topologia e deformação.
- UV, materiais, texturas e dependências.
- Polycount/LOD/colisões quando o destino for tempo real.
- Teste de exportação e reimportação.

## 2D
- Dimensões, proporção, resolução e perfil de cor.
- Camadas editáveis e nomes.
- Bordas, transparências, artefatos e legibilidade.
- Fontes e assets vinculados.
- Formato e compressão de entrega.

## UI
- Hierarquia, alinhamento, espaçamento e consistência.
- Estados vazios, erro, loading, sucesso e disabled.
- Responsividade, navegação por teclado e foco.
- Contraste, labels e acessibilidade.
- Conteúdo real, truncamento e localização.

## Relatório
Para cada achado: ID, área, severidade (bloqueador/alto/médio/baixo), evidência, impacto, passos para reproduzir e correção sugerida. Termine com aprovado, aprovado com ressalvas ou reprovado e liste o que não foi verificado.
