# knowledge-graph

Repositório à parte para reprodutibilidade do artigo T (trabalho em andamento; pt-BR; SBC; linguagem simples; sem formalismos).

- `main.tex` / `main.pdf` / `main.bbl` — artigo (rodapé da secao Reprodutibilidade aponta para este repositório).
- `sbc-template.sty` `sbc.bst` `caption2.sty` `template_sbc/` — template SBC.
- `trabalhos_relacionados/` — secao 3 + bibliografia.
- `dados/ouro_52/` — **dataset ouro validado por humano** (`grafo_ouro.ttl`, base, anotacao, exclusoes, metricas52).
- `dados/segundo_conjunto_teste2_70_nao_validado/` — **segundo conjunto (70; NAO validado; aberto)**; `FRAUDE_EMPRESA`+`com_empresa_com_pessoa`; `ttl_ok` 70/70; 6.122 triplas.
- `ontologia/` — `fr_unificada.ttl` + `shapes.ttl`.
- `scripts/` — **todos os scripts**.
- `framework_validacao/` — **framework de validacao**; **validacao das triplas na aba KG (extractor)**.
- `ARTIGO_FINAL_overleaf.zip` — pacote Overleaf.

Compilar artigo: pdflatex + bibtex. Overleaf: upload `ARTIGO_FINAL_overleaf.zip`.
Nada inventado. Servidor de validacao **sem autenticacao**; nao expor; restaurar de backup.

Submetido para: https://github.com/Paulo-Marcos-Assis/knowledge-graph.git
