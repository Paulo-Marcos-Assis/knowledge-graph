# ARTIGO FINAL — rascunho do artigo T (**TRABALHO EM ANDAMENTO**)

Artigo na disciplina **INE410160 — Grafos de Conhecimento** (UFSC, Prof. R. Fileto), formato **SBC**, pt-BR, **máx. 10 páginas**. Esta pasta é **local separado** pedido pelo autor; **nada aqui foi inventado** — todos os números vêm de artefatos verificáveis no repositório (ver `dados/` e `metricas52.json`). Pontos ainda abertos estão marcados no `.tex` (`[a validar/confirmar]`, "stop-and-ask", "trabalho em andamento").

## Overleaf

`ARTIGO FINAL/ARTIGO_FINAL_overleaf.zip` — pacote pronto. No Overleaf: **Novo projeto → Upload zip**; compilador **pdfLaTeX**; documento principal `main.tex`; BibTeX `sbc.bst`. Inclui `sbc-template.sty`, `sbc.bst`, `caption2.sty`, `trabalhos_relacionados/`, `referencias_trabalhos_relacionados.bib`, `main.bbl`, `main.pdf`, `README_OVERLEAF.md`. **Sem fórmulas matemáticas nem formalismos de computação; pt-BR; padrão SBC; trabalho em andamento.**

## Compilar

```bash
cd "ARTIGO FINAL"
export TEXINPUTS=".:template_sbc:" BSTINPUTS=".:template_sbc:"
pdflatex main.tex && bibtex main && pdflatex main.tex && pdflatex main.tex
# -> main.pdf (10 paginas)
```

Template SBC oficial **não** estava no repositório; arquivos (`sbc-template.sty`, `sbc.bst`, `caption2.sty`, `sbc-template.tex`) copiados de uma instalação local SBC para `template_sbc/`. Saída atual: `main.pdf` (10 páginas, sem erros LaTeX, sem citações indefinidas).

## Estrutura

- `main.tex` — artigo completo (Resumo + Abstract; **1. Introdução; 2. Fundamentos; 3. Trabalhos Relacionados; 4. Proposta; 5. Experimentos; 6. Metodologia; 7. Resultados; 8. Conclusões; Trabalhos Futuros; Reprodutibilidade**). Mapeia a seção *"Como isso se mapeia no artigo T"*.
- `trabalhos_relacionados/` — **movidos** os arquivos que existiam no repo sobre a seção *Trabalhos Relacionados*:
  - `trabalhos_relacionados.tex`, `TRABALHOS_RELACIONADOS_SBC.md`, `RESUMO_TRABALHOS_RELACIONADOS.md`, `referencias_trabalhos_relacionados.bib`.
  - (`Documentation/Regino-et-al.md` **não** foi movido: é a referência bibliográfica ancorada exigida em `REQUISITOS_TRABALHO.md`, não um rascunho da seção. Confirmar se o autor quer movê-lo também.)
- `ontologia/` — `fr_unificada.ttl` + `shapes.ttl`.
- `scripts/` — **todos** os scripts (`extractor_kg.py`, `extractor_kg_1118.py`, `kg_para_grafojson.py`, `grafo_export_turtle.py`, `grafo_preparar.py`, `criar_splits.py`, `chaves_estaveis`… cópia para reprodutibilidade; originais em `scripts/`).
- `framework_validacao/` — **framework de validação** desenvolvido aqui: `app.py`, `grafo.js`, `metricas_kg.py`, `metricas.py`, `chaves_estaveis.py`, `nome_norm.py`, `excluidos.py`, `preparar_dados.py`, `MANUAL_OURO.md`. **A validação das triplas é na aba `KG (extractor)`.**
- `dados/ouro_52/` — **dataset ouro validado por humano** (contribuição): `grafo_ouro.ttl` (2.494 triplas; ✓ + FNs + versão corrigida; ✗ puros fora), `grafo_base_kg.json` (82), `anotacoes_kg_val.json` (52 `done` + exclusões), `excluidos_fraude.json` (30), `metricas52.json`. Também em `validacao/grafo_ouro.ttl`.
- `dados/segundo_conjunto_teste2_70_nao_validado/` — **segundo conjunto de teste** (`teste2_70_prompt_improved.json`): **70 notícias** (`teste_2`; `split_teste_2.json`; **todas rotuladas manualmente** na origem como **fraude empresarial `FRAUDE_EMPRESA` + `com_empresa_com_pessoa`**, fonte `validacao_intersecao.sqlite` `set_id=intersecao_filtro_bertimbau`; **verificado 70/70**; isto é rótulo **documento**, ≠ validação humana **por tripla**), prompt/script **melhorado**, **qwen3.8:27**, proveniência injetada (3/doc), **`ttl_ok` 70/70**, **6.122 triplas** somadas por doc / **5.312 únicas** no grafo combinado; rdflib + SHACL + conversão; **não** humano-validado; **abertas à validação**. `teste2_70_grafo.json` (grafo convertido); `NAO_VALIDADO.json`. `kg_outputs/teste2_70_prompt_improved.json` no repo.

## Métricas (real, sem inventar)

- **Sem Jaccard** (decisão do autor). Somente **P/R/F1** por tipo de nó e por tipo de tripla, micro + macro.
- **52 docs**, ouro humano. **micro P=0,901 R=0,981 F1=0,940; macro F1=0,710; TP=840 FP=92 FN=16; pendentes=17 (doc 823)**.
- **Accuracy; Syntactic accuracy; Semantic accuracy** (referência fornecida): **avaliadas**; ver §Fundamentos/§Resultados. *Syntactic accuracy* (válidos/total por propriedade; rdflib `ttl_ok`; SHACL `sh:datatype`; `nomeNormalizado`; data; Turtle válido vs. violações SHACL): **implementável**, mas **número não reportado sem confirmação**; hoje só conformidade + contagens. *Semantic accuracy*: humano/gold + P/R/F1 (Régua A); não há dupla anotação independente + κ ainda. **Timeliness** não implementada. **Accuracy** = guarda-chuva.
- **SHACL**: Turtle sintaticamente válido (rdflib), mas **ouro atual NÃO conforma** (violações residuais; 52 notícias sem `temDataPublicacao` válida; …). A documentação interna que diz "conforme" está **superdimensionada** vs. medido. **Stop-and-ask antes de afirmar conformidade ou implementar nova métrica.**
- Ressalvas: `tipoFraude` atributo-no-nó mas ObjectProperty na ontologia (0/0/0 na tabela); macro puxado por tipos vazios; base `split_teste_2` 80/70 vs. doc; sem comparativo **pareado** P2×P3; `noticias_sem_data_valida`=52; doc 823 `done` com vereditos incompletos. (Ver `HISTORICO.md`.)

## Segundo teste (`teste2_70_prompt_improved.json`)

**70/70 processadas; `ttl_ok=true` 70; 6.122 triplas** (somadas por doc; **5.312 únicas** no grafo combinado); modelo `qwen3.8:27`; proveniência 3/doc; rdflib parseia 70/70; **SHACL não conforma**; `nomeNormalizado` `[A-Z0-9_]` 989/996; `fr:statusPessoa` em todo `fr:Pessoa` (118 `StatusNaoInformado`); `fr:tipoFraude` 80; `fr:envolvePessoa` 313 / `fr:envolveEmpresa` 199; `fr:ocorreEm` 24; `fr:envolveOrgao` 17. Saída separada `kg_outputs/teste2_70_prompt_improved.json`. **NÃO 50** (ajuste do autor).

Extraídas pela LLM **após os ajustes/melhoras**, mas **não validadas**; **abertas à validação** (aba KG extractor). Publicado separado em `dados/segundo_conjunto_teste2_70_nao_validado/`.

**Métricas possíveis:** *syntactic accuracy* + completude estrutural + SHACL **já** (sem ouro); **P/R/F1 + accurácia semântica SÓ após validação humana** (sem TP/FP/FN não se inventa); `metricas_kg.py` roda assim que houver `done=true`+vereditos (chaves estáveis). **Nenhum número inventado.**

## Fontes da referência "accuracy"

`Documentation/kg_historico/livro.txt` (cap. *Quality Assessment*; dimensões Accuracy / Syntactic accuracy / Semantic accuracy / Timeliness; métrica syntactic accuracy = inválidos/total por propriedade; semantic accuracy = verificação manual ou precisão vs. gold; cita Batini, Zaveri, Hogan et al., Martínez-Rodríguez et al.). Regino et al. (2025) `regino2025slr` é a âncora; tutorial SBBD `regino2024tutorial`.

## Segurança

Servidor `0.0.0.0:5000` **sem autenticação**; não expor além da rede; ideal `127.0.0.1`. **Não** reiniciar `validacao/app.py` sem cuidado: versões anteriores **se autocongelam e reescrevem a base ativa**; restaurar de `backups/`. Não apagar `validacao/anotacoes_kg_val.json` nem `grafo_base_kg.json`.
