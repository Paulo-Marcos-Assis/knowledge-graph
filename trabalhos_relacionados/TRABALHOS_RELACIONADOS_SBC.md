# Trabalhos Relacionados — Levantamento Bibliográfico, Quadro Comparativo e Rascunho SBC

> **Documento de trabalho** para a Seção 3 (*Trabalhos Relacionados*) do artigo final (`T`) da disciplina **INE410160 — Grafos de Conhecimento** (UFSC, Prof. R. Fileto), no formato **SBC** (máx. 10 páginas, pt-BR).
> **Data:** 2026-12-01 · **Escopo:** (i) *Text-to-KG* com LLMs guiados por ontologia e (ii) Grafos de Conhecimento para Vinculação de Registros (*Entity Resolution* / *Record Linkage*), alinhado à Etapa 2 (alvo do artigo) e à Etapa 3 (trabalho futuro).

---

## 1. Fichamento das Referências Levantadas e Verificadas

### 1.1 Âncoras já presentes no repositório

1. **Regino et al. (2025)** — *A Systematic Literature Review on RDF Triple Generation From Natural Language Texts*. *Semantic Web*, 17(1). Cópia integral em `Documentation/Regino-et-al.md`.
   - **Contribuição:** Revisão sistemática de 150 artigos (15 detalhados em 10 categorias: especificidade de idioma, redes neurais, população T-Box/A-Box, recursos léxicos, domínio específico/genérico, *Link Creation* e *surveys*).
   - **Lacunas apontadas:** Predominância absoluta de textos em **inglês**; baixa incidência de criação de links externos (*Link Creation*); ausência de *gold standards* unificados; necessidade de combinar avaliação quantitativa (por relação) e qualitativa (coerência semântica); cobertura temporal anterior à onda recente de LLMs instruídos por ontologia.
2. **Regino et al. (2024) — Tutorial 2 SBBD 2024** — *KG Generation with LLMs* (`https://sbbd.org.br/2024/tutoriais-2/`, cópia em `Documentation/kg_historico/tutorial-2/`).
   - **Contribuição:** Pipeline didático em Python (`rdflib`, Groq `llama3-70b-8192`) com *few-shot* e restrição por lista de classes/propriedades (`ontology_parts`) sobre frases sintéticas de produtos/e-commerce.
   - **Lacunas frente ao nosso trabalho:** Sem notícias reais, sem avaliação quantitativa em padrão-ouro, sem SHACL, sem proveniência formal e sem preparação para *record linkage* (além de ruídos como prefixos conversacionais e IRIs truncados).

---

### 1.2 Eixo 1 — *Text-to-Knowledge Graph* com LLMs, Ontologias, SHACL e Português

3. **Mihindukulasooriya et al. (2023) — Text2KGBench**
   - **Referência:** Mihindukulasooriya, N., Tiwari, S., Enguix, C. F., & Lata, K. *Text2KGBench: A Benchmark for Ontology-Driven Knowledge Graph Generation from Text*. *The Semantic Web – ISWC 2023* (Resources Track) / `arXiv:2308.02357`.
   - **Síntese:** Propõe *benchmark* (Wikidata-TekGen e DBpedia-WebNLG) para avaliar LLMs na geração de triplas estritamente aderentes a ontologias formais via *prompting*, medindo P/R/F1 factual, conformidade ontológica e taxa de alucinação.
   - **Relação/Lacuna:** Mostra que LLMs abertos alcançam boa aderência ao esquema, mas ainda sofrem em precisão/revocação factual estrita — justificando nossa avaliação por tipo de relação e nossa curadoria humana em grafo. Opera em inglês e sobre sentenças curtas/enciclopédicas, sem validação SHACL ou foco investigativo.

4. **Frey et al. (2023) — LLM-KG-Bench**
   - **Referência:** Frey, J., Meyer, L.-P., Arndt, N., Brei, F., & Bulert, K. *Benchmarking the Abilities of Large Language Models for RDF Knowledge Graph Creation and Comprehension: How Well Do LLMs Speak Turtle?*. *DL4KG Workshop @ ISWC 2023* (CEUR-WS) / `arXiv` (com extensões posteriores no *LLM-KG-Bench 3.0*).
   - **Síntese:** Avalia a proficiência nativa de LLMs na geração e compreensão de grafos RDF em sintaxe **Turtle**, destacando que *few-shot prompting* e checagem sintática/estrutural reduzem falhas de serialização e erros de namespace/IRI.
   - **Relação/Lacuna:** Fundamenta tecnicamente o uso de serialização Turtle direta com *few-shot* e pós-processamento determinístico de prefixos (`normalize_prefixes()` e injeção de proveniência) no nosso extrator, mas não aborda textos jornalísticos em pt-BR nem construção de padrão-ouro humano.

5. **Boylan et al. (2024) — KGValidator**
   - **Referência:** Boylan, J., Mangla, S., Thorn, D., Gholipour Ghalandari, D., Ghaffari, P., & Hokamp, C. *KGValidator: A Framework for Automatic Validation of Knowledge Graph Construction*. *Joint Proceedings of TEXT2KG and DQMLKG Workshops @ ESWC 2024* (CEUR-WS Vol-3747).
   - **Síntese:** Propõe substituir ou reduzir a validação humana na construção de KGs utilizando agentes LLM (*LLM-as-a-judge*), probabilidades de *tokens* e verificações estruturais para validar triplas geradas automaticamente.
   - **Relação/Lacuna:** Contrasta diretamente com a escolha metodológica do nosso trabalho: em notícias jurídicas/corporativas em pt-BR sujeitas à LGPD e presunção de inocência (`fr:statusPessoa`), delegar o veredito final a outro LLM introduz risco de viés e alucinação; por isso adotamos validação humana nó a nó e aresta a aresta em editor visual de grafo (Régua A).

6. **Publio & Labra Gayo (2025) — xpSHACL**
   - **Referência:** Publio, G. C., & Labra Gayo, J. E. *xpSHACL: Explainable SHACL Validation using Retrieval-Augmented Generation and Large Language Models*. *2nd LLM+Graph Workshop @ VLDB 2025*.
   - **Síntese:** Combina validação SHACL com RAG e LLMs para gerar explicações de violações de *shapes* vinculadas ao texto de origem, facilitando o diagnóstico de erros estruturais.
   - **Relação/Lacuna:** Dialoga com o papel diagnóstico de `ontologia/shapes.ttl` (`pyshacl`) e da propriedade obrigatória `fr:trechoOrigem` no nosso pipeline, embora no nosso projeto o SHACL atue como diagnóstico determinístico e não como ciclo de auto-reparo por LLM.

7. **Santos, dos Santos, & Souza (2026)**
   - **Referência:** Santos, R. L. S., dos Santos, L., & Souza, J. P. H. *Evaluating LLM-based Triple Extraction for Knowledge Graph Fact-Checking in Portuguese*. *Anais do 17º Simpósio Brasileiro em Tecnologia da Informação e da Linguagem Humana (STIL / SBC)* e ACL Anthology, out. 2026, DOI: `10.5753/stil.2026.26618`.
   - **Síntese:** Substitui OpenIE por LLMs (Sabiá-4) para extrair triplas semânticas de notícias em **português** em um pipeline de checagem de fatos, atingindo F1 = 0,9992 em cenário fechado. Contudo, os autores ressaltam que em configurações restritivas é indispensável realizar **normalização de entidades, padronização de relações e consolidação semântica**.
   - **Relação/Lacuna:** Reforça exatamente a motivação da nossa ontologia unificada `fr:` (T-Box fixa + `fr:nomeNormalizado` canônico), mas foca em *fact-checking* sem esquema ontológico rígido de domínio corporativo nem curadoria em grafo.

8. **Pinto, Silva, & Gonçalo Oliveira (2026) — RelEx-PT**
   - **Referência:** Pinto, T., Silva, C., & Gonçalo Oliveira, H. *RelEx-PT: A Portuguese Sentence-Level Relation Extraction Dataset*. *ACL Anthology*, 2026.
   - **Síntese:** Apresenta um conjunto de dados para extração de relações em nível de sentença para o português via supervisão distante com Wikidata e filtragem por NLI.
   - **Relação/Lacuna:** Evidencia o esforço recente para suprir a carência de recursos de extração relacional em português apontada por Regino et al. (2025), porém restringe-se a sentenças isoladas e predicados enciclopédicos da Wikidata, sem modelar eventos complexos multi-entidade como fraudes corporativas.

---

### 1.3 Eixo 2 — Grafos de Conhecimento para *Entity Resolution* / *Record Linkage* (Foco do Trabalho Futuro)

9. **Soylu et al. (2022) — TheyBuyForYou**
   - **Referência:** Soylu, A., Corcho, O., Elvesæter, B., Badenes-Olmedo, C., Blount, T., Yedro Martínez, F., Kovacic, M., Posinkovic, M., Makgill, I., Taggart, C., Simperl, E., Lech, T. C., Roman, D., & Lehmann, J. *TheyBuyForYou platform and knowledge graph: Expanding horizons in public procurement with open linked data*. *Semantic Web*, 2022, DOI: `10.3233/SW-210442`.
   - **Síntese:** Constrói plataforma e KG semântico integrando dados abertos de compras públicas, registros empresariais e contratos para apoiar transparência e detecção de anomalias.
   - **Relação/Lacuna:** Demonstra a relevância de KGs para cruzar empresas, licitações e órgãos públicos; entretanto, ingere bases já estruturadas/semi-estruturadas, enquanto nosso trabalho cria a ponte anterior a partir de **notícias não estruturadas em pt-BR**.

10. **Avogadro et al. (2025) — Canonical Register of Public Sector Entities**
    - **Referência:** Avogadro, R., Makgill, I., Thomas, A., Soylu, A., & Roman, D. *Building a Canonical Register of Public Sector Entities: Semantic Linking of Procurement Data at Scale*. *CEUR Workshop Proceedings*, Vol-4085 (*ISWC-C 2025*).
    - **Síntese:** Combina LLMs e KGs para reconciliar registros fragmentados de fornecedores e entidades públicas em um registro canônico, tratando variações nominais corporativas em escala.
    - **Relação/Lacuna:** Exemplifica o tipo de *record linkage* corporativo/público pretendido na Etapa 3 do nosso pipeline (equivalente brasileiro com CEIS, CNEP e quadros societários), reforçando a utilidade prática de normalizar identificadores desde a extração (`fr:nomeNormalizado` e `fr:cnpj`).

11. **Pons, Bilalli, & Queralt (2025)**
    - **Referência:** Pons, G., Bilalli, B., & Queralt, A. *Knowledge Graphs for Enhancing Large Language Models in Entity Disambiguation*. `arXiv:2505.02737` (submetido ao ISWC 2024 / revisado em 2025).
    - **Síntese:** Utiliza a estrutura de KGs (classes hierárquicas, descrições e vizinhança) para podar o espaço de candidatos e enriquecer *prompts* de LLMs na desambiguação *zero-shot* de entidades.
    - **Relação/Lacuna:** Fundamenta diretamente a heurística relacional planejada para nossa Etapa 3: em vez de buscar um nome ambíguo (ex.: *"João da Silva"*) em toda a base nacional, a estrutura do KG extraído (`fr:socioDe`, `fr:atuouComo`, `fr:envolveEmpresa`) filtra o universo de busca ao quadro societário ou órgão associado.

12. **Wang et al. (2024) — COMEM**
    - **Referência:** Wang, T., Chen, X., Lin, H., Chen, X., Han, X., Wang, H., Zeng, Z., & Sun, L. *Match, Compare, or Select? An Investigation of Large Language Models for Entity Matching*. `arXiv:2405.16884`, 2024.
    - **Síntese:** Analisa estratégias de *entity matching* com LLMs (classificação par-a-par, comparação e seleção em lista de candidatos) e propõe o *framework* COMEM para reduzir o custo quadrático de comparações e melhorar a acurácia da resolução.
    - **Relação/Lacuna:** Fornece base metodológica para a etapa futura de ranqueamento/seleção de candidatos no *record linkage*, após o bloqueio estrutural provido pelo grafo.

13. **Zheng et al. (2025) — Deg-Rag**
    - **Referência:** Zheng, Y., Yang, D., Li, J., Shang, L., Chen, L., Xu, J., & Luan, S. *Less is More: Denoising Knowledge Graphs For Retrieval Augmented Generation*. `arXiv:2510.14271`, out. 2025.
    - **Síntese:** Demonstra que KGs construídos por LLMs a partir de texto sofrem com duplicação de nós e proliferação de *aliases*, exigindo módulos explícitos de *entity resolution* para preservar caminhos válidos em consultas multi-salto.
    - **Relação/Lacuna:** Corrobora a importância de combinar canonicalização (`fr:nomeNormalizado` em ASCII maiúsculo) e validação humana em grafo já na Etapa 2, evitando que ruídos de extração comprometam consultas SPARQL e o futuro *linkage*.

---

## 2. Quadro Comparativo (Sugestão para o Artigo SBC)

| Trabalho | Domínio / Idioma | Técnica de Extração / Resolução | Ontologia & Restrições (SHACL) | Validação / Padrão-Ouro | Suporte a *Entity Resolution* / *Linkage* |
|---|---|---|---|---|---|
| **Regino et al. (2025)** | Revisão sistemática (150 estudos; predominância EN) | Taxonomia (OpenIE, SRL, *transformers*, redes neurais) | Analisa T-Box vs. A-Box; sem SHACL | Mapeia falta de *gold standards* unificados | Identifica *Link Creation* como lacuna |
| **Tutorial 2 SBBD (Regino et al., 2024)** | E-commerce sintético / EN | LLM via API (`llama3-70b-8192`), *few-shot* | Lista de classes/props (`ontology_parts`), sem SHACL | Nenhuma (sem métricas) | Não |
| **Text2KGBench (Mihindukulasooriya et al., 2023)** | Enciclopédico (Wikidata/DBpedia) / EN | LLMs (*zero/few-shot*) em sentenças | Ontologia formal + checagem de conformidade | Automática sobre *benchmarks* (P/R/F1, alucinação) | Não (avalia extração isolada) |
| **LLM-KG-Bench (Frey et al., 2023)** | Sintético e Web Semântica / EN | LLMs gerando/lendo RDF Turtle | Checagem sintática/semântica de RDF | Automática em tarefas de *benchmark* | Não |
| **KGValidator (Boylan et al., 2024)** | Multi-domínio / EN | Agentes LLM (*LLM-as-a-judge*) | Checagem estrutural e ontológica | Validação automática por LLM (sem humano) | Parcial (consistência interna) |
| **xpSHACL (Publio & Labra Gayo, 2025)** | Geral / EN | RAG + LLMs sobre relatórios SHACL | SHACL como núcleo de explicabilidade | Explicação automática de violações | Não |
| **Santos et al. (2026)** | Notícias (*fact-checking*) / **pt-BR** | LLM (`Sabiá-4`) para triplas livres | Sem T-Box fixa de domínio; aponta falta de normalização | Avaliação em cenário fechado de *fact-checking* | Aponta necessidade de normalização |
| **TheyBuyForYou (Soylu et al., 2022)** | Compras públicas / Multilíngue (EU) | ETL semântico de dados estruturados | Ontologia de compras públicas (OCDS/TBFY) | Curadoria de plataforma em produção | Sim (integração de registros empresariais) |
| **Avogadro et al. (2025)** | Compras públicas / Multilíngue | LLMs + KG para registro canônico | Esquema de entidades públicas/fornecedores | Avaliação de reconciliação em escala | **Sim** (foco em *semantic linking*) |
| **Pons et al. (2025)** | Desambiguação / EN | KG (classes/vizinhança) + LLM *zero-shot* | Hierarquia de classes do KG para poda | *Benchmarks* de *entity disambiguation* | **Sim** (foco em desambiguação) |
| **Este Trabalho** | **Fraudes corporativas (notícias reais) / pt-BR** | **LLM local/CEOS (`qwen3.8:27b` / `qwen38-rapido`), *few-shot* + pós-processamento** | **T-Box fixa (`fr:`, 13 classes) + SHACL diagnóstico + proveniência** | **Validação humana nó/aresta em grafo visual (Régua A)** | **Preparado por design** (`nomeNormalizado`, `cnpj`, relações societárias/cargos para Etapa 3) |

---

## 3. Rascunho da Seção "Trabalhos Relacionados" (Padrão SBC, pt-BR)

> Abaixo está um texto-base conciso (~1,2–1,5 página no template SBC em coluna única), pronto para ser ajustado conforme a numeração de seções e estilo BibTeX do artigo final.

### 3. Trabalhos Relacionados

A geração automática de Grafos de Conhecimento (KGs) a partir de textos em linguagem natural tem sido sistematizada recentemente por Regino et al. (2025), que analisam 150 estudos e propõem uma taxonomia em dez categorias, abrangendo especificidade de idioma, população de T-Box e A-Box, uso de modelos neurais, especificidade de domínio e criação de *links* externos (*Link Creation*). A revisão evidencia três lacunas centrais que motivam diretamente este trabalho: (i) a forte predominância de métodos voltados ao idioma inglês, com escassez de abordagens avaliadas em português; (ii) a ausência de padrões-ouro (*gold standards*) consolidados que combinem avaliação quantitativa por tipo de relação e inspeção semântica; e (iii) o baixo número de soluções que preparam as triplas extraídas para vinculação posterior a bases externas. No contexto nacional, o Tutorial 2 do SBBD 2024 (Regino et al., 2024) demonstrou a viabilidade de instruir LLMs via *few-shot* com listas de classes e propriedades (`ontology_parts`) para gerar triplas RDF, mas restringiu-se a sentenças sintéticas de comércio eletrônico em inglês, sem avaliação em padrão-ouro, sem validação SHACL e sem tratamento de proveniência ou normalização para *linkage*.

Com a popularização de LLMs generativos, surgiram *benchmarks* específicos para avaliar a geração de KGs guiada por ontologias. Mihindukulasooriya et al. (2023) introduziram o *Text2KGBench*, avaliando a capacidade de LLMs aderirem a ontologias formais ao extrair fatos de texto; os resultados mostraram que, embora os modelos respeitem com frequência a estrutura do esquema, a precisão e a revocação factual estrita permanecem desafiadoras. Complementarmente, Frey et al. (2023), no *LLM-KG-Bench*, avaliaram a proficiência de LLMs em ler e serializar diretamente sintaxe RDF/Turtle, evidenciando a sensibilidade dos modelos a inversões de *namespaces* e à qualidade dos exemplos *few-shot*. Em relação ao controle de qualidade, Boylan et al. (2024) propuseram o *KGValidator* para automatizar a validação de triplas por meio de agentes LLM, enquanto Publio e Labra Gayo (2025), com o *xpSHACL*, integraram RAG e LLMs para tornar violações SHACL explicáveis. Diferentemente dessas abordagens puramente automatizadas, o domínio de notícias sobre fraudes corporativas exige rigor jurídico e conformidade com a LGPD (como a presunção de inocência em `fr:statusPessoa`), razão pela qual nosso método combina SHACL determinístico como diagnóstico e validação humana em editor visual de grafo para estabelecer um padrão-ouro auditável.

Para a língua portuguesa, trabalhos recentes vêm explorando LLMs na extração relacional. Pinto, Silva e Gonçalo Oliveira (2026) apresentaram o conjunto *RelEx-PT* para extração de relações em nível de sentença com supervisão distante da Wikidata, enquanto Santos, dos Santos e Souza (2026) aplicaram LLMs (como o Sabiá-4) para extrair triplas livres de notícias em português em um *pipeline* de checagem de fatos. Embora alcancem alta acurácia em cenário fechado, Santos et al. (2026) apontam que a expressividade irrestrita das triplas geradas por LLMs exige normalização de entidades e padronização de relações em cenários mais restritivos — problema que enfrentamos diretamente por meio de uma T-Box fixa (`fr:`), vocabulários controlados (`TipoFraude` e `StatusProcessual`) e canonicalização explícita (`fr:nomeNormalizado`).

Por fim, como o presente experimento visa viabilizar uma etapa futura de Vinculação de Registros (*Record Linkage* / *Entity Resolution*) com bases públicas brasileiras (como CEIS, CNEP e quadros societários), este trabalho também dialoga com a literatura de KGs aplicados à resolução de entidades corporativas. Em dados de compras públicas, Soylu et al. (2022) (*TheyBuyForYou*) demonstraram o valor de integrar registros empresariais e licitações em um KG para transparência, e Avogadro et al. (2025) combinaram LLMs e KGs para construir registros canônicos de entidades públicas e fornecedores em escala. Do ponto de vista metodológico, Pons, Bilalli e Queralt (2025) mostraram que a estrutura de um KG (classes e vizinhança relacional) poda o espaço de candidatos e melhora a desambiguação *zero-shot* por LLMs, enquanto Wang et al. (2024) (*COMEM*) investigaram estratégias de comparação e seleção de candidatos para reduzir o custo quadrático do *entity matching*, e Zheng et al. (2025) evidenciaram a necessidade de resolução de entidades para eliminar redundâncias em KGs gerados por LLMs. Diferentemente de plataformas que partem de tabelas governamentais já estruturadas, nossa contribuição concentra-se na etapa anterior de extração confiável a partir de texto jornalístico não estruturado em português, preservando atributos normalizados, proveniência e vínculos societários/funcionais que servirão de filtros relacionais na etapa subsequente de *linkage*. A Tabela X sintetiza a comparação entre os trabalhos discutidos e a abordagem proposta.

---

## 4. Checklist de Uso no Artigo Final

- [ ] Inserir o **Quadro Comparativo** (Seção 2 acima) como `Tabela X` logo após o texto da Seção 3, ajustando a largura ao template SBC em coluna única.
- [ ] Converter as citações autor-data para o estilo `\cite{}` do `.bib` do projeto, conferindo DOIs/URLs finais.
- [ ] Garantir coerência numérica com o texto final das seções de Proposta e Resultados (nº de classes/triplas da `fr_unificada.ttl`, modelo-âncora e métricas finais após fechamento da Fase 4/5).
