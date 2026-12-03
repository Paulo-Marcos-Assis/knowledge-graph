/home/paulo/CascadeProjects/IE_COMPANIES/Documentation/RESUMO_TRABALHOS_RELACIONADOS.md

# Resumo — Preparação da Seção de Trabalhos Relacionados

**Data:** 2026-12-01  
**Objetivo:** Levantamento bibliográfico, quadro comparativo e versão em LaTeX (padrão SBC, compatível com Overleaf, em pt-BR) para a seção **Trabalhos Relacionados** do artigo final (`T`) da disciplina INE410160 — Grafos de Conhecimento (UFSC).

---

## O que foi feito

1. **Assimilição do contexto do repositório:** Leitura de `Documentation/GUIA_REPOSITORIO_PARA_AGENTE.txt`, `Documentation/REQUISITOS_TRABALHO.md`, `Documentation/PLAN.md`, `Documentation/METRICAS_PARCIAIS_2026-11-26.md`, `ontologia/fr_unificada.ttl`, `Documentation/Regino-et-al.md` e documentos históricos da entrega (`Documentation/kg_historico/`), respeitando todas as salvaguardas (nenhum arquivo protegido ou de dados foi alterado).
2. **Pesquisa e verificação bibliográfica na web:** Levantamento e conferência de artigos científicos em dois eixos complementares ao projeto:
   - **Eixo 1 — *Text-to-KG* com LLMs:** geração de RDF/Turtle guiada por ontologia, validação SHACL, validação humana em grafo e extração relacional em português (*Text2KGBench*, *LLM-KG-Bench*, *KGValidator*, *xpSHACL*, *RelEx-PT*, Santos et al. 2026), além das âncoras já presentes no repositório (Regino et al. 2025 e Tutorial 2 SBBD 2024).
   - **Eixo 2 — Grafos de Conhecimento para *Entity Resolution* / *Record Linkage*:** vinculação de registros corporativos e de compras públicas (*TheyBuyForYou*, Avogadro et al. 2025, Pons et al. 2025, *COMEM*, *Deg-Rag*), fundamentando a etapa futura (Etapa 3) do pipeline.
3. **Documentação e quadro comparativo em Markdown:** Consolidação do fichamento das 13 referências, tabela comparativa e rascunho em pt-BR em `Documentation/TRABALHOS_RELACIONADOS_SBC.md`.
4. **Versão LaTeX / BibTeX para Overleaf (SBC):** Geração da seção em LaTeX (`Documentation/trabalhos_relacionados.tex`) e do arquivo BibTeX (`Documentation/referencias_trabalhos_relacionados.bib`) compatíveis com `sbc-template.tex` e `sbc.bst` (usando `\usepackage{booktabs,tabularx}` e legenda acima da tabela, conforme especificação SBC).

---

## Árvore dos arquivos gerados (ASCII)

```text
IE_COMPANIES/
+-- Documentation/
    +-- TRABALHOS_RELACIONADOS_SBC.md       # Fichamento, quadro comparativo e rascunho em pt-BR
    +-- trabalhos_relacionados.tex          # Secao 3 + Tabela comparativa (SBC / Overleaf)
    +-- referencias_trabalhos_relacionados.bib  # 13 entradas BibTeX verificadas (sbc.bst)
    +-- RESUMO_TRABALHOS_RELACIONADOS.md    # Este resumo e mapa dos arquivos gerados
```
