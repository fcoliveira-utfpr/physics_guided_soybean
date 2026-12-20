# Revisão de escopo preliminar: base da literatura para o planejamento v3

**Projeto:** aprendizado profundo guiado por física para a produtividade da soja (Paraná + MS, RS, GO, MT)
**Data da busca:** 2026-12-20
**Forma de revisão:** revisão de escopo (escolha do autor). Executada no modo `lit-review` do deep-research (ARS), que não tem modo próprio para revisão de escopo. **O protocolo e o checklist PRISMA-ScR ficam com o autor.** Este documento registra a busca para que ela possa ser documentada e repetida.

> **Limites desta revisão.** (i) Uma única revisora (IA), sem triagem dupla independente. (ii) Leitura só de títulos e resumos; nenhum texto completo foi lido, por isso não há avaliação de fraquezas metodológicas dos estudos ("not assessed, read scope: abstract_only"). (iii) Toda afirmação de ausência ("nenhum estudo faz X") vale só para as buscas listadas na seção 1. (iv) Antes da submissão, a busca deve ser repetida e ampliada em Scopus e Web of Science.

---

## 1. Estratégia de busca

| # | Fonte | Consulta | Registros retornados |
|---|---|---|---|
| Q1 | Consensus (Semantic Scholar, OpenAlex, PubMed) | `soybean yield prediction deep learning Brazil municipal` | 49 |
| Q2 | Consensus | `physics-guided or knowledge-guided machine learning hybrid crop model for yield estimation` | 100 |
| Q3 | Consensus | `soil organic carbon reduces yield loss under drought crop resilience` | 60 |
| Q4 | Consensus | `machine learning crop yield models physically implausible responses counterfactual climate sensitivity compared with process-based models` | 40 |
| Q5 | Consensus | `pedotransfer functions soil water retention field capacity wilting point Brazilian soils` | 15 |
| Q6 | OpenAlex, citações | Todos os trabalhos que citam Cao et al. (2026), DOI 10.1016/j.eja.2025.127850 | 22 |
| Q7 | Busca na web | Título de Cao et al. (2026); aprendizado diferenciável de parâmetros (Tsai et al., 2021); produtos de textura do MapBiomas Solo | — |
| Q8 | Crossref e OpenAlex | Conferência de DOI, volume e páginas das referências citadas | Todas conferidas, exceto King et al. (2026), cujo DOI do artigo não foi encontrado |

**Critérios de inclusão para a síntese:** estudos que (a) combinam física ou conhecimento de processo com aprendizado de máquina para variáveis de culturas; ou (b) estimam a produtividade da soja no Brasil com ML; ou (c) testam a relação entre carbono orgânico do solo e perda de produtividade sob déficit hídrico; ou (d) avaliam a coerência física ou a interpretação de modelos de ML para produtividade; ou (e) fornecem funções de pedotransferência para solos brasileiros. Foram excluídos estudos em escala de parcela com imagens de drone ou de câmera (contagem de vagens, fenotipagem), modelos de preço e trabalhos de conferência sem resumo informativo.

---

## 2. Mapa da evidência

| Tema | Estudos-chave (com DOI conferido) | O que estabelecem | O que deixam em aberto |
|---|---|---|---|
| **T1. Integração de conhecimento e ML em culturas** | Maestrini et al. (2022); Li e Hu (2026); von Bloh et al. (2024); Shahhosseini et al. (2021); Liu et al. (2024) | Há duas famílias: modelos híbridos (acoplamento em cascata, emuladores, transferência, resíduo) e ML guiado por conhecimento (física na arquitetura ou na perda). A maioria dos estudos usa a primeira; a segunda é menos frequente (Li e Hu, 2026) | Poucos estudos colocam a física **dentro** da rede, de forma diferenciável, para produtividade regional |
| **T2. Física diferenciável na produtividade** | Cao et al. (2026), trigo, física de carbono; Hasan et al. (2026), milho irrigado, via de biomassa diferenciável + correção residual; Gao et al. (2026), soja, anisotropia angular (física de radiação); Miranda et al. (2025a, 2025b), resposta da produtividade à água ($k_y$) em escala de pixel; Solow et al. (2026), rede que parametriza um modelo biofísico diferenciável | Física diferenciável melhora acurácia e extrapolação em vários casos | Nenhum estudo encontrado compara **física de carbono × física de água × combinação × física simples** sob o mesmo protocolo; nenhum na soja em escala regional nos trópicos e subtrópicos |
| **T3. Os parâmetros físicos são de fato aprendidos?** | Tsai et al. (2021); Shen et al. (2023); Álvarez Chaves et al. (2026); Kim et al. (2025) | Em hidrologia, a parte de ML pode **sobrescrever** as restrições físicas para ganhar desempenho (Álvarez Chaves et al., 2026). Modelos híbridos acertam mais quando o parâmetro aprendido é estável e pouco sensível (Kim et al., 2025) | Nenhum estudo encontrado mede, em produtividade de culturas, quanto da previsão vem da física e quanto da rede |
| **T4. ML de soja no Brasil** | Schwalbert et al. (2020); von Bloh et al. (2023); Rodrigues et al. (2026, preprint); Mello et al. (2026); Zhang et al. (2025) | ML e LSTM preveem a soja municipal; o erro é muito maior no Sul (rRMSE > 30%) que no Centro-Norte (cerca de 4%) (von Bloh et al., 2023). Rodrigues et al. (2026) usam rede híbrida (não física) com fenologia MODIS, máscara MapBiomas e destendenciamento em 2.222 municípios. A teleconexão com o ENSO é fraca e heterogênea (Mello et al., 2026) | Nenhum estudo de soja no Brasil com física diferenciável foi encontrado |
| **T5. Plausibilidade e intervenção** | Lobell e Asseng (2017); Leng e Hall (2020); Lischeid et al. (2021); Hu et al. (2023); Sweet et al. (2023); Müller et al. (2024) | ML reproduz bem a variabilidade (Leng e Hall, 2020), mas pode acertar "pelos motivos errados" (Hu et al., 2023, com dados sintéticos). A estratégia de validação cruzada muda a interpretação; validação por agrupamento no espaço das variáveis deu as interpretações mais plausíveis (Sweet et al., 2023). Modelos de processo divergem muito nas sensibilidades a CO₂, temperatura e água; Müller et al. (2024) propõem avaliar modelos por **superfícies de resposta** a experimentos dedicados | Essa avaliação funcional ainda não foi aplicada para comparar ML puro e ML guiado por física |
| **T6. Carbono do solo e seca** | Kane et al. (2021); King et al. (2026); Droste et al. (2020); Iizumi et al. (2019); Oldfield et al. (2019); Lal (2020); Ma et al. (2023) | Milho nos EUA: mais matéria orgânica, menos perda sob seca severa, efeito menor com mais argila (Kane et al., 2021). Mas King et al. (2026), em mais de 67 mil condados-ano, acharam o maior ganho do carbono em **oferta hídrica moderada, não na seca**. O efeito do carbono na produtividade se estabiliza acima de um limiar (cerca de 2% em Oldfield et al., 2019). O efeito depende da fase da cultura (Droste et al., 2020) | Nenhum estudo encontrado para a soja no Brasil, com solos muito argilosos e intemperizados, nem com mapas anuais de carbono |
| **T7. Água disponível em solos brasileiros** | Tomasella et al. (2000); Ottoni et al. (2018); Reichert et al. (2020) | Funções de pedotransferência de clima temperado erram em solos tropicais intemperizados; funções brasileiras são melhores, sobretudo em solos argilosos | Escolher a função adequada para cinco estados com solos diferentes |

---

## 3. Síntese: o que muda no plano

1. **A lacuna precisa ser reescrita.** "Física de água em modelos guiados por física" não é inédita: Miranda et al. (2025a, 2025b) já resolvem a equação de resposta da produtividade à água dentro da rede, e Hasan et al. (2026) usam uma via de biomassa diferenciável. O que não foi encontrado é a **comparação controlada entre físicas** (carbono, água, ambas, física simples), na soja, em escala regional, com testes de identificabilidade e de intervenção. A contribuição deve ser apresentada assim.
2. **O núcleo D fica mais forte e precisa citar Miranda et al.** O núcleo D é a versão regional dessa ideia, com $k_y$ por fase calibrado para a soja brasileira (`Ky_br`) como conhecimento prévio.
3. **A identificabilidade ganha um teste a mais.** Além do E0 (gêmeos sintéticos), medir quanto a rede "sobrescreve" a física, como em Álvarez Chaves et al. (2026). Esse é o teste mais direto do eixo "interpretar".
4. **A intervenção ganha uma referência metodológica.** O E14 passa a ser uma avaliação por superfícies de resposta (CO₂, temperatura, água), como propõem Müller et al. (2024).
5. **A H5 precisa ser reformulada como hipóteses concorrentes.** A literatura diverge: o carbono protege mais na seca severa (Kane et al., 2021) ou na oferta moderada (King et al., 2026)? E o efeito cai com mais argila (Kane et al., 2021)? Nos Latossolos argilosos do Paraná, um efeito fraco é um resultado esperado e informativo.
6. **Validação cruzada.** Acrescentar a validação por agrupamento no espaço das variáveis (Sweet et al., 2023) ao lado dos blocos espaciais.
7. **Tendência.** Hu et al. (2023) mostram viés em destendenciar antes e analisar depois. Isso reforça o tratamento T2 (tendência ajustada junto com a rede).
8. **Motivação regional.** von Bloh et al. (2023) mostram erro muito maior no Sul do Brasil. Isso justifica treinar no Paraná e reforça a hipótese de que falta física de água.
9. **Concorrente direto.** Rodrigues et al. (2026, preprint SSRN) fazem aprendizado profundo híbrido para soja municipal no Brasil, sem física. É a comparação mais próxima e deve ser citada e diferenciada.
10. **ENSO.** A teleconexão é fraca (Mello et al., 2026): usar o ENSO só para estratificar as safras, sem esperar poder preditivo.
11. **Função de pedotransferência.** Tomasella et al. (2000), nacional, como principal; Reichert et al. (2020), para solos subtropicais do Sul, como sensibilidade; HYBRAS (Ottoni et al., 2018) para checagem.
12. **Textura.** O MapBiomas Solo coleção 3 traz areia, silte e argila até 100 cm, em camadas, a 30 m. Usar essas camadas para calcular a CAD na profundidade das raízes, e não só a camada de 0–30 cm.

---

## 4. Itens que esta revisão não cobriu

- Literatura sobre $k_y$ da soja: está em `Ky_br/literatura.md` e deve ser trazida para o artigo a partir de lá.
- Calibração do AquaCrop para soja no Brasil e faixas de $WP^*$ e $HI$: busca própria antes de preencher a tabela de parâmetros.
- Predição conformal com dependência espacial: busca própria antes de escrever o E8.
- Texto completo dos seis estudos mais próximos (Cao et al., 2026; Hasan et al., 2026; Miranda et al., 2025a, 2025b; Rodrigues et al., 2026; Álvarez Chaves et al., 2026): ler antes de fechar a introdução.

---

## 5. Referências (DOI conferido no Crossref ou OpenAlex em 2026-12-20)

ÁLVAREZ CHAVES, M. et al. When physics gets in the way: an entropy-based evaluation of conceptual constraints in hybrid hydrological models. **Hydrology and Earth System Sciences**, v. 30, p. 629-658, 2026. DOI: 10.5194/hess-30-629-2026.

CAO, B. et al. Physics-guided deep learning for crop yield estimation. **European Journal of Agronomy**, v. 172, 127850, 2026. DOI: 10.1016/j.eja.2025.127850.

DROSTE, N. et al. Soil carbon insures arable crop production against increasing adverse weather due to climate change. **Environmental Research Letters**, v. 15, 124034, 2020. DOI: 10.1088/1748-9326/abc5e3.

GAO, Y. et al. Improving soybean yield estimation by incorporating angular anisotropy in physics-guided deep learning. **Journal of Remote Sensing**, v. 6, 1059, 2026. DOI: 10.34133/remotesensing.1059.

HASAN, U. et al. A physics-guided deep learning framework for county-level maize yield estimation in arid irrigated regions. **Smart Agricultural Technology**, v. 14, 102215, 2026. DOI: 10.1016/j.atech.2026.102215.

HU, T. et al. Crop yield prediction via explainable AI and interpretable machine learning: dangers of black box models for evaluating climate change impacts on crop yield. **Agricultural and Forest Meteorology**, v. 336, 109458, 2023. DOI: 10.1016/j.agrformet.2023.109458.

IIZUMI, T.; WAGAI, R. Leveraging drought risk reduction for sustainable food, soil and climate via soil organic carbon sequestration. **Scientific Reports**, v. 9, 19744, 2019. DOI: 10.1038/s41598-019-55835-y.

KANE, D. A. et al. Soil organic matter protects US maize yields and lowers crop insurance payouts under drought. **Environmental Research Letters**, v. 16, 044018, 2021. DOI: 10.1088/1748-9326/abe492.

KIM, Y. et al. Physically-constrained evapotranspiration models with machine learning parameterization outperform pure machine learning: critical role of domain knowledge. **PLoS ONE**, v. 20, e0328798, 2025. DOI: 10.1371/journal.pone.0328798.

KING, A. E. et al. Soil organic carbon improves crop yield and yield resilience. **Global Change Biology**, 2026. **[conferir volume e DOI do artigo; o OpenAlex só retornou o DOI do conjunto de dados no Zenodo, 10.5281/zenodo.18916051]**

LAL, R. Soil organic matter and water retention. **Agronomy Journal**, v. 112, p. 3265-3277, 2020. DOI: 10.1002/agj2.20282.

LENG, G.; HALL, J. W. Predicting spatial and temporal variability in crop yields: an inter-comparison of machine learning, regression and process-based models. **Environmental Research Letters**, v. 15, 044027, 2020. DOI: 10.1088/1748-9326/ab7b24.

LI, J.; HU, Q. Beyond data-driven: integrating scientific knowledge and machine learning for crop prediction. **European Journal of Agronomy**, v. 180, 128261, 2026. DOI: 10.1016/j.eja.2026.128261.

LISCHEID, G. et al. Machine learning in crop yield modelling: a powerful tool, but no surrogate for science. **Agricultural and Forest Meteorology**, v. 312, 108698, 2021. DOI: 10.1016/j.agrformet.2021.108698.

LIU, L. et al. Knowledge-guided machine learning can improve carbon cycle quantification in agroecosystems. **Nature Communications**, v. 15, 357, 2024. DOI: 10.1038/s41467-023-43860-5.

LOBELL, D. B.; ASSENG, S. Comparing estimates of climate change impacts from process-based and statistical crop models. **Environmental Research Letters**, v. 12, 015001, 2017. DOI: 10.1088/1748-9326/aa518a.

MA, Y. et al. Global crop production increase by soil organic carbon. **Nature Geoscience**, v. 16, p. 1159-1165, 2023. DOI: 10.1038/s41561-023-01302-3.

MAESTRINI, B. et al. Mixing process-based and data-driven approaches in yield prediction. **European Journal of Agronomy**, v. 139, 126569, 2022. DOI: 10.1016/j.eja.2022.126569.

MELLO, F. D. C. et al. Weak and heterogeneous ENSO teleconnections to Brazilian soybean yields: a municipal-to-national assessment. **Theoretical and Applied Climatology**, v. 157, 322, 2026. DOI: 10.1007/s00704-026-06266-z.

MEYER, H.; PEBESMA, E. Predicting into unknown space? Estimating the area of applicability of spatial prediction models. **Methods in Ecology and Evolution**, v. 12, p. 1620-1633, 2021. DOI: 10.1111/2041-210X.13650.

MIRANDA, M. et al. Informed learning for estimating drought stress at fine-scale resolution enables accurate yield prediction. **Frontiers in Artificial Intelligence and Applications**, p. 5384-5391, 2025a. DOI: 10.3233/FAIA251477.

MIRANDA, M. et al. Exploring physics-informed neural networks for crop yield loss forecasting. **arXiv**, 2501.00502, 2025b. DOI: 10.48550/arXiv.2501.00502. (Preprint.)

MÜLLER, C. et al. Substantial differences in crop yield sensitivities between models call for functionality-based model evaluation. **Earth's Future**, v. 12, e2023EF003773, 2024. DOI: 10.1029/2023EF003773.

OLDFIELD, E. E.; BRADFORD, M. A.; WOOD, S. A. Global meta-analysis of the relationship between soil organic matter and crop yields. **SOIL**, v. 5, p. 15-32, 2019. DOI: 10.5194/soil-5-15-2019.

OTTONI, M. V. et al. Hydrophysical database for Brazilian soils (HYBRAS) and pedotransfer functions for water retention. **Vadose Zone Journal**, v. 17, p. 1-17, 2018. DOI: 10.2136/vzj2017.05.0095.

REICHERT, J. M. et al. Estimating water retention and availability in cultivated soils of southern Brazil. **Geoderma Regional**, v. 21, e00277, 2020. DOI: 10.1016/j.geodrs.2020.e00277.

RODRIGUES, G. L. et al. Hybrid deep learning for municipal-scale soybean yield prediction in Brazil: integrating MODIS phenology, climate anomalies, and zonal clustering. **SSRN Electronic Journal**, 2026. DOI: 10.2139/ssrn.6956819. (Preprint.)

SCHWALBERT, R. A. et al. Satellite-based soybean yield forecast: integrating machine learning and weather data for improving crop yield prediction in southern Brazil. **Agricultural and Forest Meteorology**, v. 284, 107886, 2020. DOI: 10.1016/j.agrformet.2019.107886.

SHAHHOSSEINI, M. et al. Coupling machine learning and crop modeling improves crop yield prediction in the US Corn Belt. **Scientific Reports**, v. 11, 1606, 2021. DOI: 10.1038/s41598-020-80820-1.

SHEN, C. et al. Differentiable modelling to unify machine learning and physical models for geosciences. **Nature Reviews Earth & Environment**, v. 4, p. 552-567, 2023. DOI: 10.1038/s43017-023-00450-9.

SOLOW, W. et al. A hybrid modeling framework for crop prediction tasks via dynamic parameter calibration and multi-task learning. In: **International Joint Conference on Artificial Intelligence (IJCAI)**, p. 7428-7436, 2026. DOI: 10.24963/ijcai.2026/826.

SWEET, L.-B. et al. Cross-validation strategy impacts the performance and interpretation of machine learning models. **Artificial Intelligence for the Earth Systems**, v. 2, 2023. DOI: 10.1175/AIES-D-23-0026.1.

TOMASELLA, J.; HODNETT, M. G.; ROSSATO, L. Pedotransfer functions for the estimation of soil water retention in Brazilian soils. **Soil Science Society of America Journal**, v. 64, p. 327-338, 2000. DOI: 10.2136/sssaj2000.641327x.

TSAI, W.-P. et al. From calibration to parameter learning: harnessing the scaling effects of big data in geoscientific modeling. **Nature Communications**, v. 12, 5988, 2021. DOI: 10.1038/s41467-021-26107-z.

VON BLOH, M. et al. Machine learning for soybean yield forecasting in Brazil. **Agricultural and Forest Meteorology**, v. 341, 109670, 2023. DOI: 10.1016/j.agrformet.2023.109670.

VON BLOH, M. et al. Knowledge informed hybrid machine learning in agricultural yield prediction. **Computers and Electronics in Agriculture**, v. 227, 109606, 2024. DOI: 10.1016/j.compag.2024.109606.

ZHANG, J. et al. Transfer learning for improved crop yield predictions in a cross-scale pathway: a case study for Brazilian national soybean. **International Journal of Applied Earth Observation and Geoinformation**, v. 145, 104981, 2025. DOI: 10.1016/j.jag.2025.104981.

> **Nota de autoria do texto:** esta revisão foi feita com ferramentas de IA (Claude, com o plugin ARS; busca no Consensus, OpenAlex, Crossref e na web). A declaração de uso de IA do artigo deve mencionar isso.
