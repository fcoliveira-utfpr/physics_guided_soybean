# Planejamento v3: física de carbono, de água ou ambas? Aprendizado profundo guiado por física para a produtividade da soja no Brasil

**Responsável:** Prof. Dr. Fabrício Correia de Oliveira (UTFPR – Campus Santa Helena, GAMBI-TEC)
**Documento:** planejamento interno de pesquisa, versão 3. Substitui a v2 (`planejamento_v2.md`), reestruturada com a revisão de escopo de 2026-12-20 (`revisao_escopo.md`)
**Histórico:** v1 (planejamento inicial); v2 de 2026-12-19 (modo `plan` do academic-paper, ARS, com as decisões do autor); v3 de 2026-12-20 (revisão de escopo no deep-research, ARS)
**Repositórios relacionados:** `fcoliveira-utfpr/soybean_yield_forecasts`, `aquacrop_ml`, `emulator_crop`, `dados_met` (brdwgd), `agrometeorologiapy`

> **Como ler este documento.** As seções 1 a 12 são o desenho da pesquisa revisado. A seção 13 é o plano do artigo, capítulo por capítulo. A seção 14 registra as decisões do autor e o que ainda está em aberto. Itens marcados com **[verificar]** ainda precisam ser conferidos na fonte. As referências novas da v3 tiveram o DOI conferido no Crossref ou no OpenAlex.

---

## 0. O que mudou da v2 para a v3 (com base na revisão de escopo)

| # | Achado da literatura | Mudança no plano |
|---|---|---|
| 1 | A física de água já foi colocada dentro de redes neurais para produtividade: resposta da produtividade à água em escala de pixel (Miranda et al., 2025a, 2025b) e via de biomassa diferenciável em milho irrigado (Hasan et al., 2026) | A lacuna foi reescrita (seção 1): a novidade é a **comparação controlada entre físicas** na soja, em escala regional, com testes de identificabilidade e de intervenção. O núcleo D passa a ser apresentado como a versão regional da formulação de Miranda et al. |
| 2 | Em modelos híbridos, a parte de ML pode sobrescrever as restrições físicas para ganhar desempenho (Álvarez Chaves et al., 2026) | Novo teste em E9: **quanto da previsão vem da física e quanto da rede** (H4b) |
| 3 | Modelos de processo divergem nas sensibilidades a CO₂, temperatura e água; propõe-se avaliar modelos por superfícies de resposta (Müller et al., 2024) | E14 passa a ser uma avaliação por **superfícies de resposta**, com o mesmo desenho para ML e híbridos |
| 4 | O carbono do solo protege mais sob seca severa (Kane et al., 2021) ou sob oferta hídrica moderada (King et al., 2026)? O efeito cai com mais argila (Kane et al., 2021) | H5 reformulada como **hipóteses concorrentes** H5a–H5c; nos Latossolos argilosos, um efeito fraco também é resultado informativo |
| 5 | A estratégia de validação cruzada muda a interpretação dos modelos (Sweet et al., 2023) | E1 ganha a validação por agrupamento no espaço das variáveis |
| 6 | Destendenciar antes e modelar depois introduz viés (Hu et al., 2023) | Reforça o tratamento T2 (tendência ajustada junto com a rede) como o principal |
| 7 | O erro de ML para a soja é muito maior no Sul do Brasil que no Centro-Norte (von Bloh et al., 2023) | Motivação regional explícita na introdução |
| 8 | Há um concorrente direto: rede híbrida, sem física, para soja municipal no Brasil (Rodrigues et al., 2026, preprint) | Citado e diferenciado; arquitetura semelhante entra como referência no M3/M4 |
| 9 | Teleconexão fraca do ENSO com a soja no Brasil (Mello et al., 2026) | ENSO só para estratificar as safras |
| 10 | Funções de pedotransferência brasileiras superam as temperadas em solos intemperizados (Tomasella et al., 2000; Ottoni et al., 2018) | CAD com Tomasella et al. (2000); Reichert et al. (2020) como sensibilidade no Sul; textura do MapBiomas Solo coleção 3 até 100 cm |
| 11 | O artigo dialoga com trabalhos do *European Journal of Agronomy* (Cao et al., 2026; Maestrini et al., 2022; Li; Hu, 2026; Gaso et al., 2025) | Introdução posicionada nessa conversa |

O que a v2 já havia introduzido continua valendo: clima pelo `brdwgd`, variáveis derivadas pelo `agrometeorologiapy`, núcleo D com $k_y$ do `Ky_br`, carbono do solo do MapBiomas Solo coleção 4, gêmeos sintéticos (E0), transferência externa (E2b), previsão dentro da safra (E11), intervenção (E14), pré-registro, controles contra vazamento, artigo único no *European Journal of Agronomy*.

---

## 1. Estado da arte e lacuna

> Base: `revisao_escopo.md` (busca de 2026-12-20). Toda afirmação de ausência vale só para as buscas registradas lá.

**Modelos de processo e de ML.** Modelos de processo representam a fisiologia, mas exigem muitos parâmetros e perdem desempenho em escala regional. Modelos de ML reproduzem bem a variabilidade observada (LENG; HALL, 2020), mas extrapolam mal e podem acertar pelos motivos errados (HU et al., 2023; LISCHEID et al., 2021). As duas famílias divergem nas respostas ao clima (LOBELL; ASSENG, 2017).

**Formas de integração.** A integração pode ser um acoplamento (o modelo de processo gera variáveis ou amostras para o ML) ou uma incorporação do conhecimento na arquitetura e na perda da rede (MAESTRINI et al., 2022; LI; HU, 2026). A maioria dos estudos em culturas usa o acoplamento (LI; HU, 2026); exemplos são Shahhosseini et al. (2021) e von Bloh et al. (2024). A incorporação diferenciável, em que a rede estima os parâmetros de um modelo físico e o gradiente atravessa a física, vem da hidrologia (TSAI et al., 2021; SHEN et al., 2023).

**Física diferenciável na produtividade.** Cao et al. (2026) incorporaram a física de carbono do PC model (QIAO et al., 2020; 2021) a uma LSTM-CNN para o trigo na China e reduziram o erro nos testes de extrapolação. Hasan et al. (2026) usaram uma via de biomassa diferenciável com correção residual para milho irrigado. Miranda et al. (2025a, 2025b) resolveram a equação de resposta da produtividade à água dentro da rede, em escala de pixel. Gao et al. (2026) aplicaram física de radiação (anisotropia angular) à soja. Solow et al. (2026) usaram uma rede para estimar os parâmetros de um modelo biofísico diferenciável de fenologia.

**Soja no Brasil.** Modelos de ML e LSTM já estimam a produtividade municipal (SCHWALBERT et al., 2020; VON BLOH et al., 2023; ZHANG et al., 2025), com erro muito maior no Sul que no Centro-Norte (VON BLOH et al., 2023). Rodrigues et al. (2026) usam uma rede híbrida, sem física, com fenologia MODIS, máscara MapBiomas e destendenciamento. A teleconexão com o ENSO é fraca e heterogênea (MELLO et al., 2026).

**Lacunas (limitadas às buscas da revisão de escopo):**

1. **Qual física e quanta física.** Não foi encontrado estudo que compare, com as mesmas entradas, partições e orçamento de ajuste, física de carbono, física de água, as duas combinadas e uma física simples. É a pergunta que define o desenho de núcleos A–D.
2. **Soja em escala regional nos trópicos e subtrópicos.** Não foi encontrado modelo guiado por física diferenciável para a soja no Brasil. Os 22 trabalhos que citam Cao et al. (2026) não aplicam a física deles à soja nem ao estresse hídrico.
3. **A física é de fato usada?** Em hidrologia, a parte de ML pode sobrescrever as restrições físicas (ÁLVAREZ CHAVES et al., 2026). Não foi encontrado teste equivalente para modelos de produtividade, nem teste de identificabilidade dos parâmetros com dados sintéticos.
4. **Intervenção.** A avaliação funcional por superfícies de resposta foi proposta para modelos de processo (MÜLLER et al., 2024), mas não foi encontrada aplicada à comparação entre ML puro e ML guiado por física.
5. **Carbono do solo e seca na soja.** A evidência vem de milho e trigo em clima temperado e é contraditória (KANE et al., 2021; KING et al., 2026; DROSTE et al., 2020). Não foi encontrado estudo para a soja em solos tropicais intemperizados, nem com mapas anuais de carbono.

**Caso de estudo.** A soja no Paraná reúne máscara anual (MapBiomas), ciclo de verão bem definido no EVI, cerca de 25 safras com MODIS, secas severas documentadas (por exemplo, 2008/09, 2011/12 e 2021/22, a confirmar pelos dados), transição climática Cfa–Cfb (ALVARES et al., 2013) e o erro mais alto dos modelos de ML no país (VON BLOH et al., 2023). MS, RS, GO e MT servem de teste de transferência.

---

## 2. Pergunta de pesquisa e hipóteses

**Tese (do autor):** modelos guiados por física têm valor porque permitem **interpretar** (parâmetros com significado físico), **intervir** (simular cenários de manejo e de clima com respostas coerentes) e **extrapolar** (manter o desempenho fora da distribuição de treino). Se empatarem com os modelos de aprendizado de máquina, isso mostra que modelos de ML ou IA são tão bons quanto os guiados por física para modelar a produtividade e revelar suas correlações.

**Pergunta central:** em que condições a física de carbono, a física de água ou a combinação das duas melhora a acurácia, a extrapolação, a interpretabilidade e a resposta a intervenções de um modelo de aprendizado profundo para a produtividade municipal de soja?

### 2.1 Os três eixos de valor e como cada um é medido

| Eixo | Pergunta | Experimentos | Hipóteses |
|---|---|---|---|
| Extrapolar | O erro fora da distribuição de treino é menor? | E2, E2b, E3, E4, E7, E13 | H1, H2, H3, H6 |
| Interpretar | Os parâmetros são identificáveis e coerentes com a fisiologia? A rede usa a física ou a sobrescreve? O modelo revela relações agronômicas (solo × seca)? | E0, E9, E12 | H4a, H4b, H5a–H5c |
| Intervir | As respostas a cenários contrafactuais são fisicamente coerentes? | E14 | H7 |

### 2.2 Interpretação definida antes dos resultados

| Resultado | Leitura no artigo |
|---|---|
| Híbridos melhores em extrapolação **e** coerentes em E0, E9 e E14 | A física traz ganho de acurácia e de uso: interpretação e intervenção |
| Empate em acurácia (dentro do tamanho de efeito mínimo, teste de equivalência), mas híbridos coerentes em E0/E14 e ML incoerente em E14 | Para prever, ML basta; para interpretar e intervir, a física é necessária. É a mensagem central da tese mesmo sem ganho de acurácia |
| Empate em acurácia **e** ML também coerente em E14 | Modelos de ML/IA são tão bons quanto os guiados por física para modelar a produtividade e as correlações. Relatar como resultado principal, com o teste de equivalência |
| Híbridos piores | Relatar; investigar por E5 (ablação) e E0 se a física está mal especificada para a soja |

Esta tabela entra no pré-registro.

| Código | Hipótese (forma falseável) | Experimento | Teste estatístico | Resultado que refuta |
|---|---|---|---|---|
| H1 | Os híbridos têm RMSE menor que a LSTM-CNN pura (M4) nos testes de extrapolação espacial e temporal | E2, E3 | Bootstrap pareado por bloco; Diebold–Mariano; Holm | IC 95% da diferença de RMSE inclui zero em E2 e E3 |
| H2 | Núcleos com água (B, C, D) superam o núcleo só de carbono (A) nas safras de seca | E4 | Bootstrap pareado sobre anomalias negativas | A ≤ B, C, D nas safras de seca |
| H3 | A vantagem dos híbridos aumenta quando o treino diminui | E7 | Interação fração × modelo (modelo misto) | Interação nula ou de sinal contrário |
| H4a | Os parâmetros físicos são identificáveis e variam com o déficit hídrico e a latitude dentro das faixas da literatura | E0, E9 | Recuperação no gêmeo sintético; correlação parcial | Erro de recuperação > 20% ou parâmetros colados nos limites |
| H4b (v3) | A camada física responde por parte substancial da previsão dos híbridos; a rede não a sobrescreve (ÁLVAREZ CHAVES et al., 2026) | E9 | Fração da variância de $\hat{Y}$ explicada por $Y_{fis}$; informação mútua entre $Y_{fis}$ e $\hat{Y}$; variabilidade dos parâmetros dinâmicos | $Y_{fis}$ explica pouco de $\hat{Y}$, ou os parâmetros variam sem relação com o clima |
| H5a (v3) | O carbono orgânico do solo reduz a perda de produtividade sob déficit hídrico | E12 | Interação SOC × déficit reprodutivo, com efeitos fixos de município e safra | Interação nula ou de sinal contrário |
| H5b (v3) | Hipóteses concorrentes sobre a forma: o efeito é máximo sob déficit severo (KANE et al., 2021) **ou** sob déficit moderado (KING et al., 2026) | E12 | Efeito do SOC por classe de déficit (sem, moderado, severo) | Decide entre as duas; os dois resultados são publicáveis |
| H5c (v3) | O efeito do SOC diminui com o teor de argila (KANE et al., 2021) | E12 | Interação tripla SOC × déficit × argila | Efeito igual entre classes de argila |
| H6 (nova) | O erro dos híbridos cresce mais devagar que o da M4 com a distância de extrapolação | E2, E2b, E3, E13 | Inclinação do erro em função da distância de dissimilaridade | Inclinações iguais (IC sobrepostos) |
| H7 (nova) | Sob intervenções contrafactuais, os híbridos produzem respostas monotônicas e de magnitude compatível com modelos de processo e com o $k_y$ por fase; a M4 viola essas restrições com mais frequência | E14 | Taxa de violações de monotonicidade; erro da resposta em relação à referência de processo; teste de proporções pareado | Taxas iguais entre híbridos e M4 |

A **métrica principal** (pré-registrada) é o RMSE sobre as anomalias destendenciadas em E2. Todas as outras métricas são secundárias.

---

## 3. Objetivos

**Geral:** desenvolver, calibrar e validar modelos de aprendizado profundo guiados por física, com quatro representações físicas de complexidade crescente, para a produtividade municipal de soja no Paraná, com transferência para MS, RS, GO e MT, e identificar em que condições cada uma melhora a extrapolação, a interpretabilidade e a resposta a intervenções em relação a modelos de aprendizado de máquina e de processo.

**Específicos:**

1. Construir uma base municipal semanal, reprodutível e versionada, de clima (BR-DWGD), variáveis agrometeorológicas derivadas, solo dinâmico (carbono orgânico anual e textura), sensoriamento remoto e fenologia para as safras 2000/01 a 2024/25.
2. Implementar em PyTorch quatro núcleos físicos diferenciáveis: (A) GPP por otimalidade; (B) GPP com estresse hídrico; (C) produtividade da água do AquaCrop; (D) produtividade atingível da Zona Agroecológica com $k_y$ por fase.
3. Testar a identificabilidade dos parâmetros físicos (gêmeos sintéticos) e medir quanto da previsão vem da física e quanto da rede.
4. Quantificar acurácia e extrapolação (espacial, temporal, para outros estados, em secas e em função da distância de dissimilaridade), com validação em blocos e testes entre modelos.
5. Estimar intervalos de previsão calibrados (predição conformal) e avaliar a previsão dentro da safra.
6. Testar se o carbono orgânico do solo modula a resposta da produtividade ao déficit hídrico, em que intensidade de déficit e com que dependência da argila.
7. Avaliar a coerência física das respostas de cada modelo a intervenções contrafactuais (déficit por fase, água suplementar, data de semeadura, temperatura e CO₂).

---

## 4. Área, período e unidade de análise

- **Domínio de treino:** Paraná, municípios-safra com área de soja ≥ 1.000 ha. Mesorregiões do IBGE (10) para os testes espaciais.
- **Domínio de transferência externa (E2b), no mesmo artigo:** MS, RS, GO e MT, só como teste, sem retreino, para medir a extrapolação para zonas Cfa, Cfb, Aw e Am. A base desses estados é montada com o mesmo pipeline (BR-DWGD, MapBiomas, MODIS e IBGE cobrem o país todo; o `Ky_br` também). Os quatro estados ficam no artigo (decisão do autor).
- **Período:** safras 2000/01 a 2024/25. Os três conjuntos principais cobrem o período: MODIS (desde 2000), BR-DWGD (até 2025-12-31) e MapBiomas Solo coleção 4 (1985–2025).
- **Unidade:** município × safra; passo semanal da semeadura aparente à maturação.

---

## 5. Dados

| Componente | Fonte e ferramenta | Resolução | Uso |
|---|---|---|---|
| Produtividade, área plantada e colhida | IBGE/PAM, SIDRA 1612 | Municipal, anual | Variável resposta |
| Máscara de soja | MapBiomas, classe soja (coleção vigente) | 30 m, anual | Agregação e ponderação |
| Clima diário: `pr`, `Tmax`, `Tmin`, `Rs`, `RH`, `u2`, `ET` | **BR-DWGD v_3.2.4 via `brdwgd` 0.2.1** (XAVIER et al., 2022) | 0,1°, diário, 1961–2025 | Entradas da rede e dos núcleos |
| Clima alternativo | ERA5-Land; NASA/POWER | 0,1°; 0,5° | Sensibilidade (E6) |
| Estações | INMET (asset `projects/fcoliveira/assets/inmet_pr_diario`) | Pontual | Checagem de viés (ver nota 5.2) |
| Variáveis derivadas | **`agrometeorologiapy` 1.6.0** (DOI 10.5281/zenodo.25064450) | Diário → semanal | ETo, VPD, balanço hídrico, ISNA, SPI/SPEI, graus-dia, Yp e Yw |
| Carbono orgânico do solo | **MapBiomas Solo coleção 4 (beta)**, asset `projects/mapbiomas-public/assets/brazil/soil/collection4/mapbiomas_brazil_collection4_soil_carbon_v1`, bandas `carbon_<ano>` | 30 m, anual, 0–30 cm, t ha⁻¹ | Covariável dinâmica; H5 |
| Textura / granulometria | MapBiomas Solo coleção 3 (areia, silte e argila em camadas até 100 cm) | 30 m, estático | CAD por função de pedotransferência; argila como moderadora em E12 |
| Solo, alternativa | SoilGrids; PronaSolos | 250 m | Sensibilidade da CAD (E6) |
| Amostras de solo | SoilData (repositório do MapBiomas) | Pontual | Checagem do SOC e da textura nos municípios |
| $k_y$ por fase da soja | **Repositório `Ky_br`** (github.com/fcoliveira-utfpr/Ky_br): ensaio de abrigo móvel virtual com DSSAT 4.8.2 CROPGRO-Soybean, 224 pontos de grade de 1°, safras 2000/01–2023/24, 3 tipos de solo, fases S–R1, R1–R5, R5–R7, R7–R8 (`resultados/nacional_dom/ky.csv` e `ky_com_fatores.csv`) | Ponto de 1° × safra × fase | Valores iniciais e faixas do núcleo D; M6; referência em E9 e E14 |
| NDVI, EVI | MODIS MOD13Q1 / MYD13Q1 | 250 m, 16 dias | Fenologia, entrada da rede |
| FPAR, LAI | MODIS MOD15A2H / MYD15A2H | 500 m, 8 dias | Perda de dossel observado |
| CO₂ | NOAA, Mauna Loa | Anual | P-model |
| ENSO | NOAA ONI | Mensal | Só estratificação das safras; a teleconexão com a soja no Brasil é fraca (MELLO et al., 2026) |
| Relevo | SRTM | 30 m | Altitude, declividade |
| Validação independente da GPP | SIF (por exemplo, GOSIF ou TROPOMI) **[verificar produto e período]** | 0,05° | E9 |

### 5.1 Clima com o `brdwgd`

- **Ponderação pela soja.** `bd.serie_area(..., area="municipio")` dá a média simples das células do município. Como a soja não ocupa o município de forma uniforme, a série municipal será calculada com `bd.mapa(...)` (cubo de células) e ponderada pela fração de soja de cada célula de 0,1°, obtida agregando a máscara de 30 m do MapBiomas do mesmo ano. A média simples fica como variante no E6.
- **Municípios pequenos.** Registrar `n_celulas` de `bd.municipios()`. Municípios com 1–2 células recebem um indicador e entram numa análise de sensibilidade.
- **Versão congelada.** Fixar `brdwgd==0.2.1` e os hashes sha256 dos arquivos no repositório, porque o próprio pacote alerta que uma atualização do BR-DWGD pode mudar resultados.
- **Escala.** Extração diária, agregação semanal por `bd.agregar` ou na própria rotina, para manter o mesmo calendário dos índices MODIS.

### 5.2 Nota sobre independência da validação climática

O BR-DWGD é interpolado a partir de estações, inclusive do INMET. Comparar a grade com as mesmas estações não é validação independente. O texto deve tratar essa comparação como checagem de viés, e a robustez a fontes de clima deve vir da comparação com ERA5-Land e NASA/POWER (E6), que não usam as estações da mesma forma.

### 5.3 Variáveis agrometeorológicas com o `agrometeorologiapy`

| Variável | Função (API em inglês) | Uso |
|---|---|---|
| ETo FAO-56 | `eto_penman_monteith`, com `net_radiation`, `saturation_vapour_pressure`, `actual_vapour_pressure`, `slope_vapour_pressure_curve`, `psychrometric_constant`, `atmospheric_pressure` | Núcleos C e D, balanço hídrico. Comparar com o `ET` do próprio BR-DWGD (controle de qualidade: diferenças > 5% indicam erro de entrada) |
| VPD ($D$ na eq. 6) | `vapour_pressure_deficit` | Núcleos A e B |
| PAR | $PAR \approx 0{,}48\,R_s$ convertido para mol fóton m⁻² **[verificar fator]** | Núcleos A e B |
| Balanço hídrico da cultura e ISNA/WRSI | `crop_water_balance` | $K_s$, ISNA por fase, classificação das secas |
| SPI e SPEI | módulo `precipitation` | Classificação das safras de seca (E4) e estratificação |
| Graus-dia | `maturity_date` | Checagem da fenologia do EVI |
| Estresse térmico | módulo `climate_risk` | Covariável (dias com Tmax acima do limiar no florescimento) |
| Yp e Yw da Zona Agroecológica | `potential_yield`, `attainable_yield` | Baseline M6 e núcleo D |
| Métricas | `model_evaluation` (RMSE, d de Willmott, NSE, KGE) | Avaliação padronizada |

**Ponto de engenharia:** os núcleos físicos precisam de gradientes. O `agrometeorologiapy` trabalha com NumPy/pandas e serve para (i) as variáveis de entrada, que não precisam de gradiente, e (ii) como **implementação de referência** dos núcleos C e D: a versão em PyTorch deve reproduzir a saída do pacote com tolerância de 10⁻⁶ em testes unitários, como já previsto para o `pyrealm` no núcleo A.

### 5.4 Solo com o MapBiomas Solo

- **SOC dinâmico.** Média ponderada pela soja de `carbon_<ano>` por município e safra.
- **Risco de circularidade.** O mapa de SOC da coleção 4 foi produzido por aprendizado de máquina com preditores que incluem clima, índices de vegetação e trajetórias de uso do solo. Usar o SOC do próprio ano como entrada pode reintroduzir, de forma indireta, informação de clima e de vegetação daquele ano. Três controles:
  1. usar o **SOC defasado** (safra anterior) ou o **SOC médio de um período de referência** (por exemplo, 2000–2004) como variável principal;
  2. no E12, comparar o efeito com o SOC defasado e com o SOC fixo;
  3. comparar com amostras de campo do SoilData nos municípios onde houver.
- **Textura.** MapBiomas Solo coleção 3: areia, silte e argila em camadas de 0–10 a 60–100 cm, 30 m, estáticos. Média ponderada pela soja por município.
- **CAD.** Umidade na capacidade de campo e no ponto de murcha pela função de pedotransferência de Tomasella et al. (2000), desenvolvida com solos brasileiros e aplicável aos cinco estados. Variantes no E6: Reichert et al. (2020), para solos subtropicais do Sul, e a CAD do SoilGrids. Checagem com o HYBRAS (OTTONI et al., 2018) nos municípios com perfis. A CAD é integrada na profundidade efetiva das raízes, usando as camadas até 100 cm.
- **Por que isso importa para a H5.** O carbono aumenta mais a retenção na capacidade de campo que no ponto de murcha (LAL, 2020), e o efeito depende da textura (KANE et al., 2021). Por isso a argila entra no E12 como moderadora.
- **Incerteza.** A página da coleção 4 não informa camadas de incerteza. Conferir no ATBD da coleção 4. Se não houver, a incerteza do SOC entra por perturbação (E6).
- **Citação.** Licença CC BY 4.0. A página não traz DOI; conferir no ATBD a forma de citação recomendada **[verificar]**.

---

## 6. Preparação dos dados

**(i) Agregação espacial.** Igual à v1: só pixels de soja do ano; para FPAR/LAI (500 m), média ponderada pela fração de soja, descartando pixels com fração < 0,5. NDVI e EVI ficam em 250 m, para a fenologia. Os limiares 0,3 e 0,7 entram na análise de sensibilidade (E6).

**(ii) Fenologia.** SOS, POS e EOS pelo limiar de amplitude no EVI suavizado por Savitzky–Golay (eq. 1 da v1), com $f = 0{,}2$ e sensibilidade de 0,1 a 0,5. Checagem cruzada com as janelas do ZARC e com a maturação estimada por graus-dia (`maturity_date`).

**(iii) Filtros.** Sem filtro de produtividade baixa (diferente de Cao et al., 2026). Remoção apenas de inconsistências evidentes. Registrar em tabela suplementar quantos registros cada filtro remove.

**(iv) Passo temporal.** Semanal, comprimento fixo de 22 semanas com máscara.

**Semanas válidas.** Cada município-safra é uma série de 22 semanas de MODIS (EVI, FPAR, LAI). Semanas com nuvem são marcadas pela banda de qualidade do produto e mascaradas. Critério principal, seguindo o precedente de Cao et al. (2026): descartar o registro só quando houver 1 semana válida ou menos; preencher as falhas por interpolação linear e manter uma máscara indicando as semanas preenchidas. Sensibilidade: mínimo de 14, 18 e 20 semanas válidas. A contagem de registros perdidos em cada limiar é feita no piloto, sem olhar a produtividade.

**(v) Tendência tecnológica, sem vazamento.** Tratamentos T1 (destendenciamento por município), T2 (tendência aditiva ajustada junto com a rede) e T3 (ano como entrada). T2 é o tratamento principal, porque destendenciar antes e modelar depois introduz viés (HU et al., 2023); T1 fica como comparação, por ser o mais usado. **A tendência é ajustada só com as safras de treino de cada dobra** e extrapolada para o teste. Ajustar a tendência com a série inteira e depois separar treino e teste é vazamento e infla o desempenho temporal.

**(vi) Normalização por dobra.** Médias e desvios para padronizar as entradas são calculados só no treino de cada dobra.

**(vii) Balanço hídrico.** Diário, FAO-56 (eqs. 2–4 da v1), calculado com `crop_water_balance` e reimplementado em PyTorch para os núcleos B e C.

---

## 7. Núcleos físicos diferenciáveis

### 7.0 Reimplementação do modelo de Cao et al. (2026) sem o código original

O código de Cao et al. (2026) não está disponível. O núcleo A e a arquitetura podem ser **reimplementados** a partir de fontes publicadas, mas não **replicados** de forma exata. O artigo deve usar o termo "reimplementação" e nunca afirmar que reproduz os números de Cao et al.

| Componente | Fonte para reimplementar | Grau de fidelidade |
|---|---|---|
| GPP por otimalidade (P-model) | Equações em Wang et al. (2017) e Stocker et al. (2020); implementações de referência `pyrealm` (Python) e `rpmodel` (R), versão a fixar no `uv.lock` | Alto: a versão em PyTorch é testada contra o `pyrealm` com tolerância de 10⁻⁶ |
| Extensão do P-model para trigo (PC model) | Equações publicadas em Qiao et al. (2020) (lido; versão do autor em `refs/`) e Qiao et al. (2021) | Médio: a GPP e o balanço de carbono do LAI são gerais para C3; a fenologia, a alocação para a produtividade e os valores dos parâmetros são do trigo e precisam ser trocados (seção 7.5.1) |
| Arquitetura LSTM-CNN, perda física, conhecimento prévio | Descrição em Cao et al. (2026): texto e figuras (lido). O material suplementar (Tabela S3, arquitetura; Texto S1, perda; Tabela S5, custo) **não está acessível** | Baixo: tamanhos das camadas, pesos da perda e hiperparâmetros terão de ser escolhidos por nós |

**Procedimento:**

1. **Artigo lido (2026-12-20); material suplementar inacessível.** O que o texto informa está na seção 7.0.1. A declaração de dados é "Data will be made available on request": os dados não são públicos.
2. **Se os autores enviarem dados e suplemento** (pedido do passo 5): rodar a reimplementação nos dados de trigo deles e comparar com os números publicados. Diferenças até cerca de 10% no RMSE são esperadas e devem ser relatadas.
3. **Caso contrário (cenário de trabalho):** verificar a fidelidade por coerência: (a) testes unitários da camada física contra o `pyrealm`; (b) o padrão qualitativo das ablações de Cao et al. (ganho maior da física nos testes de extrapolação) deve aparecer também no H-A.
4. **Tabela "Cao et al. (2026) × este estudo"** no material suplementar, com cada escolha marcada como "igual ao artigo", "adaptada para a soja" ou "não descrita, escolhida por nós", com a justificativa.
5. **Pedir código, dados e material suplementar aos autores** (e-mail ao autor de correspondência, L. Yu) e registrar a data do pedido. Se chegar antes da submissão, rodar a versão original no E2 como checagem.
6. **Ajuste de hiperparâmetros igual para todos.** Como os hiperparâmetros do H-A não estão descritos, todos os modelos passam pelo mesmo orçamento de ajuste (seção 8). Isso evita a crítica de que o H-A foi prejudicado por uma reimplementação ruim. Cao et al. não fizeram ajuste sistemático ("determined based on multiple experiments or prior knowledge"), então qualquer ajuste sistemático e igual para todos já é mais rigoroso que o original.

### 7.0.1 O que o artigo de Cao et al. (2026) informa (lido em 2026-12-20)

| Item | Cao et al. (2026) | Uso neste estudo |
|---|---|---|
| Física | PC model (QIAO et al., 2020, 2021, 2023): GPP por otimalidade (P-model, configuração BRC) como camada física; balanço de carbono do LAI como termo da perda | Núcleo A segue o mesmo desenho |
| Rede | LSTM + CNN 1D + pooling + camadas densas; a CNN reduz o RMSE em 11% na ablação | Mesma família (M4 e híbridos) |
| Parâmetros físicos | Dinâmicos, previstos por sub-rede a partir do clima; valores iniciais e faixas do PC model | Igual, com valores para a soja (7.5.1) |
| Perda | MSE da produtividade + balanço de carbono do LAI + MSE entre FPAR do LAI previsto e FPAR do MODIS + penalidade de afastamento dos valores padrão | Igual (eq. 12 da v1); pesos não publicados, entram no ajuste |
| Entradas | Clima horário do ERA5-Land agregado por semana, CO₂, solo (areia, silte, argila, C, N, P, K, pH), relevo, NDVI, FPAR | Equivalentes brasileiros (seção 5) |
| Série | 20 semanas com preenchimento; registros com 1 semana ou menos de dados descartados; falhas preenchidas por interpolação linear | Precedente para o critério de semanas válidas (6, iv) |
| Base | 3.765 condados-ano, 5 províncias, 2000–2019 | Paraná terá ordem de grandeza parecida |
| Testes | 5 dobras aleatórias; deixar uma província fora (5); deixar um ano fora (19); treino:validação 7:3 | E1, E2 e E3 são mais rigorosos (blocos espaciais, tendência só no treino) |
| Resultados | Validação aleatória: RMSE 0,51 t/ha, NRMSE 8,9%, ganho máximo de 5% sobre os modelos convencionais. Deixar-um-fora: redução média do RMSE de até 15%. Ablação de toda a física: RMSE +21% | Escala para o tamanho de efeito mínimo (seção 10) |
| Custo | 2 min e 2 GB por teste; máquina não informada | Base para estimar o custo no piloto |
| Limitações declaradas por eles | Identificabilidade e separação entre parâmetros físicos e rede ("future work on parameter identifiability and disentanglement would be valuable"); intervalos de previsão calibrados; climas extremos não testados explicitamente | Respondidas por H4a/H4b (E0, E9), E8 e E4/E2b. Citar literalmente na introdução |

**Consequência para o artigo:** a pergunta central não depende de reproduzir os números de Cao et al. O que importa é comparar os núcleos A, B, C e D entre si e contra o ML **na mesma implementação**, com as mesmas entradas e o mesmo ajuste. A reimplementação entra como limitação declarada, não como falha do desenho.

Os núcleos A, B e C seguem as seções 7.1 a 7.3 da v1 (eqs. 5 a 11). Novidade da v2:

### 7.4 Núcleo D, produtividade atingível da Zona Agroecológica

$$
Y_{p} = f_{AEZ}(T, R_s, \text{lat}, LAI, HI) \qquad \text{(eq. 13)}
$$

$$
Y_{w} = Y_{p} \prod_{j=1}^{4}\left[1 - k_{y,j}\left(1 - \frac{ET_{a,j}}{ET_{c,j}}\right)\right] \qquad \text{(eq. 14)}
$$

em que: $Y_p$ é a produtividade potencial (kg ha⁻¹), calculada pelo modelo da Zona Agroecológica (DOORENBOS; KASSAM, 1979; implementação de referência em `potential_yield`); $Y_w$ é a produtividade atingível limitada por água (kg ha⁻¹); $k_{y,j}$ é o fator de resposta da produtividade à água na fase $j$ (adimensional); $ET_{a,j}$ e $ET_{c,j}$ são a evapotranspiração real e a da cultura na fase $j$ (mm), do balanço hídrico.

Os parâmetros dinâmicos do núcleo D são $k_{y,j}$ e $HI$. É o núcleo mais simples e serve de controle: se D já alcançar B e C, o ganho vem da representação da água, e não da física detalhada de carbono ou de transpiração.

**$k_y$ do `Ky_br`.** As quatro fases do núcleo D são as mesmas do `Ky_br` (S–R1, R1–R5, R5–R7, R7–R8). Para cada município:

- **Valor de referência $k_{y,j}^0$:** mediana do $k_y$ da fase nos pontos de 1° do `Ky_br` mais próximos, interpolada para o centroide da soja do município, usando o tipo de solo dominante do município (o `Ky_br` mostra que o solo é o principal fator de variação).
- **Faixa:** do percentil 5 ao 95 do `Ky_br` naquela região e solo, ampliada em ±10% para não forçar a rede a ficar dentro de um intervalo simulado.
- **Variação entre safras:** o `Ky_br` mostra que o $k_y$ muda com a intensidade do déficit (no enchimento, de 1,28 com déficit severo a 1,65 com reposição de 50% da ETm). Isso justifica deixá-lo dinâmico, previsto pela sub-rede a partir do déficit da fase.
- **Datas das fases no município:** semeadura aparente pelo EVI; R1, R5 e R7 pela soma térmica até cada estádio, calibrada com as durações de fase simuladas no `Ky_br` (`ky_com_fatores.csv` traz a duração de cada fase); checagem com POS e EOS do EVI.

Medianas nacionais do `Ky_br`, para referência: 0,28 (S–R1), 0,91 (R1–R5), 1,39 (R5–R7) e 0,00 (R7–R8). Os valores da FAO-33 usados na comparação devem ser conferidos na fonte original, como o próprio `Ky_br` indica.

**Cuidado de circularidade:** o `Ky_br` foi simulado com o mesmo BR-DWGD. Ele é usado como conhecimento prévio e como **referência de processo independente da produtividade observada**, nunca como alvo de treino. Em E9, a comparação $k_y$ estimado × `Ky_br` mede coerência com um modelo de processo, não acerto contra uma medição.

### 7.5 Parâmetros dinâmicos e conhecimento prévio

Parâmetros previstos por uma sub-rede a partir do clima da safra, da latitude e do SOC: $\beta$, $\varphi_0$, $\eta_L$, $LMA$, $\gamma$, $WP^*$, $HI$, $p$, $k_{y,j}$. Valores iniciais e faixas da literatura de soja, da calibração do AquaCrop-OSPy no Paraná (KELLY; FOSTER, 2021) e do `Ky_br` para $k_{y,j}$ (seção 7.4). Valores de partida levantados na seção 7.5.1.

### 7.5.1 Valores de partida dos parâmetros (levantamento de 2026-12-20)

| Parâmetro | Núcleo | Valor de partida | Fonte | Situação para a soja |
|---|---|---|---|---|
| $\beta$ (razão de custos) | A, B | 146 | Wang et al. (2017); Qiao et al. (2020) | Geral para C3. Usar |
| $c^*$ | A, B | 0,41 | Wang et al. (2017); Qiao et al. (2020) | Geral para C3. Usar |
| $\Phi_0$ (rendimento quântico intrínseco) | A, B | $(0{,}352 + 0{,}021T - 0{,}00034T^2)/8$ (configuração BRC) | Qiao et al. (2020), a partir de Bernacchi et al. (2003); `rpmodel` dá $k_\varphi$ = 0,0818 com dependência de temperatura | Geral para C3. Usar |
| $k$ (extinção da luz) | A, B | 0,5 | Qiao et al. (2020) | Valor genérico; conferir para soja |
| $\rho$ (g de biomassa por g de C) | A, B | 2,5 | Qiao et al. (2021) | Geral. Usar |
| $BPE$ (eficiência de produção de biomassa, biomassa/GPP) | A, B | 0,55 (faixa 0,45–0,65) | He et al. (2019): culturas agrícolas 0,55 ± 0,06 com observações e 0,50 ± 0,10 nos modelos; Campioli et al. (2015): sistemas manejados têm BPE maior que os naturais (0,46 ± 0,01); Qiao et al. (2021) usaram 0,5 para trigo | Usar 0,55 |
| $\gamma$ (fração da biomassa total para folhas) | A, B | 0,33 (0,28–0,39) | Calculado de Portes e Araújo (2012), tabela 3: massa seca de folhas verdes / massa seca total, soja BRS Favorita, Goiânia, de 30 a 65 dias após a emergência | Valor brasileiro de soja. Usar; diminui no fim do ciclo |
| $LMA$ (massa foliar por área) | A, B | 40 g m⁻² (faixa 25–50) | Calculado de Portes e Araújo (2012): 34–46 g m⁻²; de Koller (1972), área/massa de 222–388 cm² g⁻¹: 26–45 g m⁻²; Hayes et al. (2019): 23,5–74,9 g m⁻², média 41,2 (n = 402, um cultivar no Canadá) | Valor de soja. Varia com a posição no dossel, a fase e a luz; o aumento com o CO₂ (+0,05 g m⁻² por ppm) vem do trigo (QIAO et al., 2020) e fica como opção |
| $\eta_L$ e $\varepsilon$ da formulação de 2020 | — | 0,32 e 0,72 (trigo, um sítio) | Qiao et al. (2020) | **Substituídos** por $\rho \cdot BPE$ e $\gamma$ da formulação de 2021, que tem valores de soja |
| $WP^*$ (produtividade da água normalizada) | C | 15 g m⁻² (padrão); 15,5 g m⁻² (calibrado no Brasil) | AquaCrop-OSPy, bloco "Soybean"; Silva et al. (2018), Matopiba | Usar 15; faixa de 13 a 18 a definir |
| $HI_0$ (índice de colheita de referência) | C, D | 0,40 (faixa 0,25–0,50) | AquaCrop-OSPy; Umburanas et al. (2022): HI = 0,0025 × ano de lançamento − 4,6743 em 26 cultivares do Sul, ou seja, cerca de 0,24 nas cultivares de 1965 e 0,36 nas de 2015 (calculado da regressão do artigo; HI = grãos / biomassa aérea em R8, sem as folhas caídas); Todeschini et al. (2019) confirmam o aumento | O HI sobe com o ano: justifica deixá-lo dinâmico ou ligado à tendência tecnológica |
| Limiares de estresse do AquaCrop | C | Expansão: 0,15–0,65 (padrão) ou 0,30–0,65 (calibrado); estômatos: 0,6 (padrão) ou 0,70 (calibrado); senescência: 0,7 (padrão) ou 0,35 (calibrado) | AquaCrop-OSPy; Silva et al. (2018) | Usar o calibrado brasileiro como partida |
| $p$ (fração de depleção) | B, C, D | 0,50, corrigido por $p = 0{,}50 + 0{,}04(5 - ET_c)$, limitado a 0,1–0,8 | FAO-56, tabela 22 | Usar |
| Profundidade de raiz | B, C, D | 0,6–1,3 m (FAO-56); até 2,0 m (AquaCrop); 0,6 a 1,8 m conforme a cultivar (Silva et al., 2018) | FAO-56; AquaCrop-OSPy; Silva et al. (2018) | Fixar a partida em 1,0 m e testar 0,6 e 1,5 m no E6 |
| Temperatura base | Fenologia | 5 °C (AquaCrop) | AquaCrop-OSPy; Silva et al. (2018) | Usar; o PC model usa 0 °C, que é do trigo |
| $k_{y,j}$ por fase | D | Medianas 0,28; 0,91; 1,39; 0,00 | `Ky_br` | Usar (seção 7.4) |

**Formulação adotada para o núcleo A: a de Qiao et al. (2021).** Biomassa total $TB = \rho \cdot BPE \cdot \sum GPP$ e LAI pelo balanço $LAI \cdot LMA = \gamma \cdot TB$. Vantagens sobre a de 2020: (a) os parâmetros têm valores medidos em soja ($\gamma$, $LMA$); (b) traz um LAI limitado por água, $LAI_{max} = \min(LAI_c, LAI_w)$, com $LAI_w$ derivado da chuva da estação, que é uma ponte natural para o núcleo B; (c) a alocação abaixo do solo cresce com a seca ($f_{un} = -0{,}11\alpha + 0{,}29$ no trigo, com $\alpha$ = ETr/ET de equilíbrio).

**Checagem de ordem de grandeza da GPP (E9):** em três torres de fluxo de soja nos EUA, a GPP da estação variou de 586 a 1.194 g C m⁻², o pico de 9,6 a 18 g C m⁻² d⁻¹, e o rendimento quântico aparente máximo foi cerca de 0,053 mol CO₂ mol⁻¹ (WAGLE et al., 2015). A GPP simulada pelos núcleos A e B deve cair nessa faixa.

**Duas adaptações obrigatórias do PC model para a soja:**

1. **Alocação para a produtividade.** No PC model, $Y = (a \cdot N + b)[1 - \exp(c \cdot AB)] + d$, com N = adubação nitrogenada e efeito aleatório da cultivar de trigo (QIAO et al., 2020). A soja fixa nitrogênio e o IBGE não informa cultivar, então essa equação não se aplica. No H-A, a passagem da biomassa para a produtividade fica com a rede (como no "yield allocation module" de Cao et al.), com a forma saturante de Qiao et al. como opção testada no E5.
2. **Fenologia.** O PC model usa o esquema do LPJmL para trigo (base 0 °C, inflexões 0,89 e 10). Para a soja, usar a semeadura aparente pelo EVI e a soma térmica com base de 5 °C calibrada com as durações do `Ky_br` (seção 7.4).

**Todos os parâmetros do núcleo A têm agora valor de partida para soja ou geral para C3.** Para todos eles, o E0 mostra se são identificáveis; o que não for fica fixo e isso é declarado.

**Restrição de faixa:** saída da sub-rede passada por sigmoide escalonada para a faixa $[\theta_{min}, \theta_{max}]$, mais a penalidade de conhecimento prévio da eq. 12. Registrar a fração de estimativas que fica a menos de 5% dos limites; muitas estimativas nos limites indicam que a faixa ou a física está errada.

### 7.6 Função de perda

Igual à eq. 12 da v1. Os pesos $\lambda$ entram no mesmo orçamento de ajuste de hiperparâmetros de todos os modelos. Para o núcleo D, $\mathcal{L}_{fis}$ é a consistência entre $ET_a$ do balanço e a transpiração implícita na cobertura prevista.

---

## 8. Modelos comparados

| Código | Modelo | Grupo |
|---|---|---|
| M0 | Persistência da tendência (só a tendência tecnológica) | Referência nula |
| M1 | AquaCrop-OSPy: parâmetros padrão da soja (com os limiares de Silva et al., 2018), ajustando só $WP^*$ e $HI_0$ com as produtividades do IBGE das safras de treino de cada dobra | Processo |
| M6 (novo) | Zona Agroecológica, Yw com $k_{y,j}$ fixos do `Ky_br` por município e solo (`attainable_yield`, `ky=[...]` por fase) | Processo simples |
| M3 | Modelo do `soybean_yield_forecasts` (por exemplo, gradient boosting) | Aprendizado de máquina |
| M4 | LSTM-CNN pura | Aprendizado profundo |
| M5 | LSTM-CNN com saídas de M1 e M6 como entradas | Combinado |
| H-A | Núcleo A (carbono) | Guiado por física |
| H-B | Núcleo B (carbono + água) | Guiado por física |
| H-C | Núcleo C (AquaCrop) | Guiado por física |
| H-D (novo) | Núcleo D (Zona Agroecológica) | Guiado por física |

M2 (DSSAT/CROPGRO) não roda como modelo comparado; o CROPGRO entra indiretamente pelo `Ky_br` (prior do núcleo D e referência em E9 e E14).

**Comparação justa:** mesmas entradas, partições, orçamento de ajuste (por exemplo, 50 tentativas de Optuna por modelo e por dobra) e **10 sementes por configuração**. O resultado de cada modelo é a média do conjunto das 10 sementes, e a variação entre sementes é relatada.

---

## 9. Experimentos

| Código | Experimento | O que muda em relação à v1 |
|---|---|---|
| **E0 (novo)** | **Gêmeos sintéticos.** Gerar produtividades com AquaCrop-OSPy e com o modelo da Zona Agroecológica, com parâmetros conhecidos que variam com clima e latitude, sobre o clima real dos municípios. Treinar H-C e H-D nesses dados e medir o erro de recuperação dos parâmetros | Testa H4 antes dos dados reais; se a recuperação falhar, a interpretação física de E9 não se sustenta |
| E1 | 5 blocos espaciais contíguos; divisão aleatória só para quantificar a inflação | v3: acrescenta a validação por agrupamento no espaço das variáveis, que deu as interpretações mais plausíveis em Sweet et al. (2023) |
| E2 | Deixar uma mesorregião de fora (10 testes) | Teste da métrica principal |
| **E2b (novo)** | **Transferência externa**: modelos treinados só no Paraná aplicados, sem retreino, a MS, RS, GO e MT | Substitui a antiga Fase B; é o teste mais duro de extrapolação climática |
| E3 | Origem móvel e deixar uma safra de fora, com T1–T3 | Tendência ajustada só no treino |
| E4 | Secas retiradas do treino. Classificação por SPEI-3 no período reprodutivo e ISNA (`agrometeorologiapy`) + anomalia destendenciada | Critério de seca definido antes de olhar os resultados |
| E5 | Ablações | Acrescenta: SOC removido; núcleo D com $k_y$ fixos |
| E6 | Sensibilidade às fontes | Clima: BR-DWGD (ponderado pela soja × média simples) × ERA5-Land × NASA/POWER. Solo: CAD MapBiomas × SoilGrids; SOC do ano × defasado × fixo; SOC perturbado. FPAR/LAI: limiar de fração de soja 0,3 × 0,5 × 0,7 |
| E7 | Curvas de aprendizado (10–100% dos municípios de treino) | Análise por modelo misto, não só visual |
| E8 | Predição conformal por blocos espaciais (80% e 95%) | Relatar cobertura condicional em secas e por mesorregião |
| E9 | Verificação física | $k_{y,j}$ estimados comparados com o `Ky_br` (por fase, região e solo) e com a FAO-33; SIF como validação independente da GPP. v3: **contribuição da física** (H4b): fração da variância de $\hat{Y}$ explicada por $Y_{fis}$ e informação mútua entre os dois, seguindo a lógica de Álvarez Chaves et al. (2026) |
| E10 | Incorporado ao E14 | — |
| **E11 (novo)** | **Previsão dentro da safra**: séries cortadas em R1, R3, R5 e 30 dias antes da colheita, completadas com a climatologia do BR-DWGD (1991–2020) | Mostra em que fase a física passa a ajudar |
| **E12** | **Carbono do solo e seca (H5a–H5c)**: modelo de painel $\Delta Y_{m,t} = \sum_c \beta_c\,[D_{m,t}=c] + \sum_c \gamma_c\,[D_{m,t}=c] \times SOC_m + \delta\,(D \times SOC \times Argila)_{m,t} + \alpha_m + \tau_t + \varepsilon$, com $D$ = classe de déficit reprodutivo (sem, moderado, severo, pelo ISNA); o mesmo contraste nas derivadas do melhor híbrido | v3: testa as hipóteses concorrentes de Kane et al. (2021) e King et al. (2026) e o papel da argila |
| **E13 (novo)** | **Erro × distância de extrapolação**: índice de dissimilaridade no espaço das entradas (área de aplicabilidade, MEYER; PEBESMA, 2021) para cada teste de E2, E2b e E3; ajustar erro ~ distância por modelo | Testa H6 com uma curva em vez de 10 números |
| **E14 (novo)** | **Intervenção contrafactual** (ver 9.1) | Testa H7 e o eixo "intervir" da tese |

### 9.0 Critérios de seca (E4 e E12)

| Índice | Corte | Fonte | Uso |
|---|---|---|---|
| ISNA (ETr/ETm) na floração e enchimento de grãos | Favorável > 0,65; intermediária 0,55–0,65; desfavorável < 0,55 | Farias et al. (2001), base do ZARC da soja | Classes do E12: sem déficit (> 0,65), moderado (0,55–0,65), severo (< 0,55); seca no E4 = severo |
| ISNA no estabelecimento | Deficiência severa: ≤ 0,50 | Portarias do ZARC da soja, MAPA (Paraná, 2026/27), que mantêm o corte de 0,55 na floração e enchimento | Filtro de safras com falha de estabelecimento |
| SPEI-3 no período reprodutivo | ≤ −1 moderada; ≤ −1,5 severa; ≤ −2 extrema | McKee et al. (1993); cálculo do SPEI conforme Beguería et al. (2013) | Segundo critério e sensibilidade |

**Cautelas:** as classes de McKee foram feitas para o SPI e podem não servir a todos os climas (PANIGRAHI et al., 2024); há quem recomende limites por local (LEASOR et al., 2020). Por isso o SPEI é critério secundário, e o ISNA, que é agronômico e oficial no Brasil, é o principal.

**Decisão:** as três classes do E12 vêm de Farias et al. (2001), que as definiram para a fase mais crítica (floração e enchimento de grãos), a mesma usada aqui. O SPEI-3 entra como sensibilidade.

### 9.1 E14, intervenção contrafactual por superfícies de resposta

O E14 segue a avaliação funcional proposta por Müller et al. (2024) para modelos de processo: cada modelo é submetido a experimentos dedicados ao longo dos fatores CO₂, temperatura e água, e a forma da resposta é comparada. A novidade é aplicar essa avaliação tanto aos modelos de ML quanto aos híbridos.

Para uma amostra estratificada de municípios-safra do teste (normais, secas e úmidas), cada modelo treinado recebe entradas modificadas e a resposta prevista é comparada com uma referência de processo. Além das intervenções isoladas abaixo, temperatura (0, +1, +2, +3 °C) e água (chuva × 0,6, 0,8, 1,0, 1,2) são combinadas numa grade, para formar a superfície de resposta de cada modelo:

| Intervenção | Como é aplicada nas entradas | Referência de processo | Restrição física esperada |
|---|---|---|---|
| Déficit imposto por fase | Chuva zerada numa fase (S–R1, R1–R5, R5–R7), balanço hídrico recalculado com `crop_water_balance` | Perda prevista por $1 - Y_a/Y_m = k_{y,j}(1 - ET_a/ET_m)$ com o $k_y$ do `Ky_br` | Perda maior em R5–R7 que em R1–R5, e maior que em S–R1; perda nunca negativa |
| Água suplementar | Déficit removido (ISNA = 1 em todo o ciclo) | M1 (AquaCrop) e M6 | Produtividade não diminui |
| Data de semeadura | Série deslocada em −20, −10, +10, +20 dias, com clima e fenologia recalculados | M1 (AquaCrop) | Coerência de sinal com M1 |
| Temperatura +2 °C | Tmax e Tmin + 2 °C, ETo e VPD recalculados | M1, M6 | Sinal e magnitude da resposta |
| CO₂ + 100 ppm | Só nos núcleos A e B e no M1 | P-model e AquaCrop | Aumento pequeno e positivo |

**Métricas:** taxa de violação das restrições (monotonicidade, sinal, ordem entre fases); erro da resposta em relação à referência de processo; dispersão da resposta entre as 10 sementes. Para a M4 e a M3, que não têm entradas de fase nem de CO₂, as intervenções entram pelas variáveis climáticas modificadas.

**Limite a declarar:** a referência de processo também é um modelo. O E14 mede coerência física, não acerto contra uma observação de campo. Se houver ensaios de data de semeadura ou de irrigação no Paraná na literatura, usá-los como checagem pontual.

---

## 10. Métricas e estatística

- Métricas como na v1, calculadas com `agrometeorologiapy.en.model_evaluation` mais KGE; todas também sobre as anomalias destendenciadas.
- **Autocorrelação espacial dos resíduos:** I de Moran por safra.
- **Testes entre modelos:** bootstrap pareado por bloco espacial (E1, E2), Diebold–Mariano (E3), correção de Holm. Relatar a diferença e o IC 95%, não só o p.
- **Tamanho do efeito mínimo de interesse (pré-registrado como regra, não como número):** o menor ganho de RMSE nas anomalias em E2 considerado relevante é o **dobro da variação do RMSE da M4 entre sementes**, medida no piloto só com dados de treino. Diferenças menores serão descritas como equivalentes, com teste de equivalência (TOST) com essa margem. Escala de referência: em Cao et al. (2026), o ganho foi de até 5% na validação aleatória e de até 15% nos testes deixar-um-fora. Um número pequeno demais não é melhor: com ele, qualquer ruído vira diferença e o empate da tabela 2.2 nunca pode ser concluído.
- **Limiar da H4b:** calibrado no E0. Nos gêmeos sintéticos se sabe quando a física é usada; mede-se a fração da variância de $\hat{Y}$ explicada por $Y_{fis}$ num híbrido normal e num híbrido com a camada física embaralhada. O valor que separa os dois vira o critério, fixado antes dos dados reais.
- **H7 dispensa limiar absoluto:** compara a taxa de violações dos híbridos com a da M4 (teste de proporções pareado), com a mesma lógica de equivalência.
- **Pré-registro no OSF** depois do piloto e do E0, antes de rodar E2–E4 e E12: hipóteses, métrica principal, critérios de seca, regras do efeito mínimo e do limiar da H4b, e testes. O texto declara que o piloto e o E0 não usaram os conjuntos de teste.

---

## 11. Implementação e reprodutibilidade

- **Máquina:** os modelos rodam em outra máquina, a definir. Esta (Intel i5 de 2017, 8 GB, sem GPU, pouco disco livre) serve para o planejamento e para testes pequenos. Ordem de grandeza: só o E2 tem cerca de 6 redes × 10 dobras × (tentativas de ajuste + sementes), alguns milhares de treinos; o tempo real por treino sai do piloto.
- **Estratégia de ajuste (para caber no orçamento):** ajustar os hiperparâmetros uma vez, dentro do treino do E2, e reutilizar nos outros experimentos; 10 sementes no E2 e 5 nos demais.
- **Ambiente:** Python ≥ 3.10; `brdwgd==0.2.1`, `agrometeorologiapy==1.6.0`, `pyrealm`, `aquacrop` (AquaCrop-OSPy), PyTorch, Optuna; `uv.lock` ou `requirements.txt` com versões fixas.
- **Estrutura do repositório:** `data_pipeline/` (GEE para MODIS, máscara e solo; `brdwgd` para clima), `physics/` (núcleos A–D com testes contra `pyrealm`, AquaCrop-OSPy e `agrometeorologiapy`), `models/`, `experiments/` (um arquivo de configuração por experimento), `analysis/`.
- **Testes unitários** dos núcleos contra as implementações de referência e testes de gradiente (`torch.autograd.gradcheck`).
- **Dados:** base municipal semanal publicada no Zenodo com DOI; código no GitHub com release vinculado ao artigo.
- **Autocitação.** `brdwgd` e `agrometeorologiapy` são do próprio autor. Citar sempre a fonte primária (XAVIER et al., 2022; ALLEN et al., 1998; DOORENBOS; KASSAM, 1979) e o pacote como software, com versão e DOI. Manter a proporção de autocitações abaixo de cerca de 15% das referências.

---

## 12. Riscos e mitigação (acréscimos à v1)

| Risco | Efeito | Mitigação |
|---|---|---|
| Parâmetros não identificáveis | Interpretação física fraca | E0 antes de E9; se falhar, relatar e reduzir o número de parâmetros dinâmicos |
| SOC circular com clima e vegetação | H5 confundida | SOC defasado ou fixo; comparação com SoilData; E6 |
| Coleção 4 do MapBiomas Solo é beta | Mudança de valores após a submissão | Registrar a versão do asset e a data do download; repetir E12 se sair a versão final |
| Ganho pequeno dos híbridos | Resultado "negativo" | O desenho com M0, M6 e H-D responde à pergunta "quanta física" mesmo com ganho pequeno; teste de equivalência permite afirmar "não há ganho" de forma rigorosa |
| BR-DWGD suaviza extremos diários | Estresse subestimado | Índices relativos (SPEI, ISNA); ERA5-Land no E6 |
| `Ky_br` ainda não publicado em periódico | Revisor pode questionar a origem dos valores | Citar o repositório com versão fixa (tag ou commit); descrever o método no suplementar; se o artigo do `Ky_br` sair antes, citar o artigo |
| Escopo amplo para um único artigo | Texto longo, revisão difícil | Fio condutor pelos três eixos; E6 e E7 no suplementar |
| Custo computacional (10 modelos × 10 sementes × muitas dobras) | Atraso | Estimar antes: ~2 min por treino (CAO et al., 2026) × número de treinos; priorizar E2 e E4 |
| Concorrente publicado antes (Rodrigues et al., 2026, hoje preprint; novos trabalhos que citam Cao et al.) | Perda de novidade | Contribuição centrada na comparação entre físicas, na identificabilidade e na intervenção, que nenhum deles faz; repetir a busca da revisão de escopo antes da submissão |
| Revisor considera o núcleo D igual a Miranda et al. (2025a, 2025b) | Novidade questionada | Citar e diferenciar: escala regional, $k_y$ por fase calibrado para a soja brasileira, comparação com outras físicas |
| Efeito do SOC fraco nos solos argilosos | H5 "negativa" | Previsto por Kane et al. (2021); H5b e H5c tornam o resultado informativo em qualquer direção |

---

## 13. Plano do artigo (capítulo por capítulo)

**Tipo:** artigo original (IMRaD), único e completo. **Extensão:** cerca de 9.000 palavras no texto principal, com material suplementar para E6, E7 e detalhes dos núcleos. **Periódico:** *European Journal of Agronomy* (decisão 14.1, item 8).

**Fio condutor:** o artigo avalia os modelos guiados por física nos três eixos da tese, sempre contra o mesmo conjunto de modelos de ML e de processo. Cada seção de resultados responde a um eixo; a discussão junta os três e aplica a tabela 2.2.

| Seção | Argumento central | Evidência | Palavras |
|---|---|---|---|
| 1 Introdução | (§1) A soja no Sul do Brasil é onde o ML mais erra, e a água é o principal fator de perda. (§2) ML e modelos de processo têm limites complementares; a integração vem crescendo, mas quase sempre por acoplamento. (§3) A física diferenciável já foi usada com carbono (trigo), biomassa (milho) e resposta à água (escala de pixel), mas nunca comparada entre si. (§4) Não se sabe se a rede usa a física ou a sobrescreve, nem se as respostas a intervenções são coerentes. (§5) O carbono do solo pode amortecer a seca, mas a evidência é contraditória e vem de clima temperado. (§6) Objetivos e hipóteses | von Bloh et al. (2023); Maestrini et al. (2022); Li e Hu (2026); Cao et al. (2026); Hasan et al. (2026); Miranda et al. (2025a); Álvarez Chaves et al. (2026); Müller et al. (2024); Kane et al. (2021); King et al. (2026) | 1.100 |
| 2 Material e métodos | 2.1 Área e dados; 2.2 Variáveis agrometeorológicas e solo; 2.3 Quatro núcleos físicos e modelos de comparação; 2.4 Desenho de avaliação por eixo; 2.5 Estatística e pré-registro | Seções 4–10 | 3.000 |
| 3.1 Resultados: identificabilidade | Os parâmetros podem ser recuperados? Condição para interpretar o resto | E0 | 300 |
| 3.2 Resultados: extrapolar | Desempenho geral, espacial, temporal, externo e em função da distância; efeito do tamanho amostral | E1, E2, E2b, E3, E7, E13 | 900 |
| 3.3 Resultados: secas e qual física | Água × carbono × ambas × física simples nas safras de seca; ablações | E4, E5 | 600 |
| 3.4 Resultados: interpretar | Parâmetros estimados × `Ky_br` e literatura; importância por fase; carbono do solo modulando a perda na seca | E9, E12 | 700 |
| 3.5 Resultados: intervir | Respostas contrafactuais e violações físicas | E14 | 500 |
| 3.6 Resultados: incerteza e previsão na safra | Cobertura dos intervalos; habilidade de R1 a R7 | E8, E11 | 400 |
| 4 Discussão | (a) o que a física de água acrescenta à de carbono, em diálogo com Cao et al. (2026) e Miranda et al. (2025a); (b) quando a física simples basta; (c) se a rede usou a física (H4b), em diálogo com Álvarez Chaves et al. (2026); (d) o que os parâmetros e a interação solo × seca dizem sobre a soja, frente a Kane et al. (2021) e King et al. (2026); (e) quando ML basta e quando não basta (tabela 2.2), frente a Hu et al. (2023) e Lischeid et al. (2021); (f) limitações: produtividade do IBGE, grade climática, SOC beta, referência de processo em E14 | Todos | 1.800 |
| 5 Conclusões | Resposta direta à pergunta central, eixo por eixo | — | 250 |

**Figuras do texto principal (8):** (1) área de estudo e esquema dos quatro núcleos; (2) recuperação de parâmetros (E0); (3) RMSE por modelo e teste com IC, incluindo a transferência externa; (4) erro × distância de extrapolação; (5) erro nas safras de seca e ablações; (6) $k_y$ estimado × `Ky_br` e interação SOC × ISNA; (7) respostas contrafactuais e taxa de violações (E14); (8) habilidade ao longo da safra e cobertura dos intervalos.

**Material suplementar:** E6 (fontes de dados), E7 (curvas de aprendizado completas), equações e testes unitários dos núcleos, tabela de parâmetros, contagem de registros removidos por filtro, pré-registro.

**Seções obrigatórias:** disponibilidade de dados e código, contribuições (CRediT), conflito de interesses, financiamento, declaração de uso de IA, limitações.

### 13.0 Posicionamento frente aos trabalhos mais próximos

| Trabalho | O que faz | O que este estudo acrescenta |
|---|---|---|
| Cao et al. (2026) | Física de carbono diferenciável, trigo, China | Física de água e combinações; soja; identificabilidade; intervenção |
| Hasan et al. (2026) | Via de biomassa diferenciável + correção residual, milho irrigado | Cultura de sequeiro em que a água limita; comparação entre físicas |
| Miranda et al. (2025a, 2025b) | Resposta da produtividade à água dentro da rede, escala de pixel | Escala regional; $k_y$ por fase da soja brasileira como conhecimento prévio; comparação com física de carbono |
| Rodrigues et al. (2026, preprint) | Rede híbrida sem física, soja municipal no Brasil | Física diferenciável; extrapolação e intervenção avaliadas |
| von Bloh et al. (2023) | ML para soja municipal no Brasil | Física; foco no Sul, onde o erro deles é maior |
| Kane et al. (2021); King et al. (2026) | Carbono do solo e seca em milho e outras culturas, EUA | Soja em solos tropicais; carbono anual; teste das hipóteses concorrentes |

### 13.1 Teste de força dos argumentos (pontos fracos previstos e resposta)

| Crítica provável do revisor | Onde está o ponto fraco | Resposta preparada |
|---|---|---|
| "Os parâmetros físicos só absorvem o erro da rede" | Interpretação de E9 | E0 com gêmeos sintéticos; fração de estimativas nos limites da faixa; contribuição da física (H4b) |
| "A física de água em redes neurais já existe" | Novidade | Seção 13.0: a novidade é a comparação controlada entre físicas, a identificabilidade e a intervenção |
| "O ganho vem da tendência tecnológica" | E3 | Tendência ajustada só no treino; métrica principal sobre anomalias; M0 como referência |
| "O efeito do SOC é confundido com clima e manejo" | E12 | SOC defasado ou fixo; efeitos fixos de município e safra; comparação com SoilData; leitura associativa, não causal |
| "A referência de E14 é outro modelo, não a realidade" | E14 | Declarado como coerência física; checagem com ensaios de campo publicados, se houver |
| "O $k_y$ do prior e a referência de E9 vêm da mesma fonte" | E9 | Comparar o $k_y$ estimado com e sem a perda de conhecimento prévio (E5); se a rede só copiar o prior, o $k_y$ não muda entre safras secas e úmidas |
| "Escopo grande demais para um artigo" | Extensão | Fio condutor pelos três eixos; E6 e E7 no suplementar; uma figura por eixo |
| "Produtividade do IBGE tem erro" | Variável resposta | Filtros de consistência; métricas sobre anomalias; erro do IBGE como limite inferior discutido |

---

## 14. Decisões do autor

### 14.1 Registradas em 2026-12-19

1. **Tese:** os modelos guiados por física valem porque permitem interpretar, intervir e extrapolar. Se empatarem com ML ou IA, isso mostra que esses modelos são tão bons quanto os guiados por física para modelar a produtividade e as correlações. → Seções 2, 2.1 e 2.2.
2. **Contribuição:** todas as perguntas (qual física, quanta física, identificabilidade, carbono do solo, intervenção) são respondidas, organizadas pelos três eixos. → Seção 13.
3. **H5 fica no artigo.** → E12, seção 3.4 do artigo.
4. **Um único artigo, completo.** A antiga Fase B vira o teste de transferência externa E2b.
5. **$k_y$ por fase do `Ky_br`**, com citação do repositório. → Seções 5, 7.4, 8, E9 e E14.

6. **Código de Cao et al. (2026): não disponível.** O núcleo A e a arquitetura serão reimplementados (seção 7.0).
7. **Estados do E2b:** MS, RS, GO e MT, todos.
8. **Periódico-alvo: *European Journal of Agronomy*** (o mesmo de Cao et al., 2026). Consequências:
   - o artigo dialoga diretamente com Cao et al.; os autores deles são revisores prováveis, por isso a seção 7.0 e a tabela de diferenças são essenciais;
   - o periódico é de agronomia: a discussão deve dar peso ao resultado agronômico (H5, o $k_y$ por fase, as respostas às intervenções), e não só ao método;
   - conferir no guia para autores do periódico: limite de palavras e de figuras, highlights, resumo, resumo gráfico, declaração de uso de IA e política de dados e código **[verificar; o guia não pôde ser lido automaticamente]**. Ajustar a extensão da seção 13 a esse limite.
9. **Escala de 500 m:** opção (a). FPAR e LAI agregados a 500 m, ponderados pela fração de soja, com limiar de 0,5 (0,3 e 0,7 na sensibilidade); NDVI e EVI em 250 m.
10. **Limiares:** área mínima de soja de 1.000 ha por município-safra; séries de 22 semanas.

11. **Revisão de escopo** (2026-12-20) como base da introdução, com o protocolo PRISMA-ScR a cargo do autor (`revisao_escopo.md`).

12. **Ordem de trabalho** (2026-12-20): piloto sem conjuntos de teste → E0 → literatura dos cortes e parâmetros → pré-registro. O efeito mínimo e o limiar da H4b entram como regras (seção 10).
13. **Máquina:** os modelos rodam em outra máquina; esta serve para o planejamento.
14. **Cao et al. (2026):** artigo lido; material suplementar sem acesso; dados só mediante pedido. Cenário de trabalho: reimplementação verificada por coerência (seção 7.0).

### 14.2 Ainda em aberto

**Antes do pré-registro (definem o desenho):**

1. **Máquina de execução:** definir qual será, para fechar a estimativa de custo depois do piloto.
2. **Pedido aos autores de Cao et al.** de código, dados e material suplementar (não bloqueia; o cenário de trabalho não depende da resposta).

**Antes da redação e da submissão:**

3. **Guia para autores do *European Journal of Agronomy*:** conferir os limites e ajustar a seção 13.
4. **Ler o texto completo** dos seis trabalhos mais próximos (Cao et al., 2026, já lido; Hasan et al., 2026; Miranda et al., 2025a, 2025b; Rodrigues et al., 2026; Álvarez Chaves et al., 2026) antes de fechar a introdução.
5. **Repetir a busca** em Scopus e Web of Science; completar o protocolo PRISMA-ScR.
6. **DOI do artigo de King et al. (2026)** no *Global Change Biology*.

---

## 15. Cronograma (trimestres)

| Atividade | T1 | T2 | T3 | T4 | T5 | T6 |
|---|---|---|---|---|---|---|
| Piloto sem conjuntos de teste: semanas válidas, variação entre sementes, tempo por treino | X | | | | | |
| Pré-registro no OSF (com a tabela 2.2), depois do piloto e do E0 | | X | | | | |
| Base do Paraná: clima (`brdwgd`), derivadas (`agrometeorologiapy`), MODIS, máscara, solo, `Ky_br` por município | X | X | | | | |
| Base dos estados do E2b (mesmo pipeline) | | X | X | | | |
| Calibração AquaCrop-OSPy e Zona Agroecológica; gêmeos sintéticos (E0) | X | X | | | | |
| Baselines M0, M1, M3–M6 | | X | X | | | |
| Núcleos A–D em PyTorch com testes | | X | X | | | |
| E1–E5, E2b, E13 | | | X | X | | |
| E6–E9, E11, E12, E14 | | | | X | X | |
| Redação, revisão interna e submissão | | | | | X | X |

---

## Referências novas em relação à v1

> As referências da v1 continuam valendo (ver `planejamento.md`). As referências da literatura levantada na revisão de escopo estão completas, com DOI, em `revisao_escopo.md`, seção 5, e não são repetidas aqui. Abaixo ficam as fontes de dados e de software.

DOORENBOS, J.; KASSAM, A. H. **Yield response to water**. Rome: FAO, 1979. (FAO Irrigation and Drainage Paper, 33).

MAPBIOMAS. **MapBiomas Solo, coleção 3**: granulometria (areia, silte e argila) e textura, 0–100 cm, 30 m. Disponível em: https://brasil.mapbiomas.org. Licença CC BY 4.0. **[verificar forma de citação no ATBD]**

MAPBIOMAS. **MapBiomas Solo, coleção 4 (beta)**: carbono orgânico do solo, 0–30 cm, 1985–2025. Disponível em: https://brasil.mapbiomas.org/iniciativas-e-produtos/solo/carbono-organico-do-solo/. Licença CC BY 4.0. **[verificar forma de citação no ATBD]**

MEYER, H.; PEBESMA, E. Predicting into unknown space? Estimating the area of applicability of spatial prediction models. **Methods in Ecology and Evolution**, v. 12, p. 1620-1633, 2021. DOI: 10.1111/2041-210X.13650.

OLIVEIRA, F. C. de. **agrometeorologiapy**: agrometeorology formulas in Python. Versão 1.6.0. 2026. Software. DOI: 10.5281/zenodo.25064450.

OLIVEIRA, F. C. de. **brdwgd**: dados meteorológicos diários em grade do Brasil (BR-DWGD, 1961–2025) em Python. Versão 0.2.1. 2026. Software. Disponível em: https://pypi.org/project/brdwgd/.

OLIVEIRA, F. C. de. **Ky_br**: coeficiente de resposta da produtividade ao déficit hídrico por fase da soja no Brasil. Repositório de código e dados. GitHub, 2026. Disponível em: https://github.com/fcoliveira-utfpr/Ky_br. **[conferir ano e, se houver, DOI do Zenodo ou do artigo publicado]**

VAN ITTERSUM, M. K. et al. Yield gap analysis with local to global relevance: a review. **Field Crops Research**, v. 143, p. 4-17, 2013. DOI: 10.1016/j.fcr.2012.09.009.

XAVIER, A. C.; SCANLON, B. R.; KING, C. W.; ALVES, A. I. New improved Brazilian daily weather gridded data (1961–2020). **International Journal of Climatology**, v. 42, n. 16, p. 8390-8404, 2022. DOI: 10.1002/joc.7731.

### Referências do levantamento de 2026-12-20 (cortes de seca e parâmetros)

Dados bibliográficos conferidos na fonte. Os marcados com [completar] precisam de volume, páginas ou DOI antes da redação.

BEGUERÍA, S.; VICENTE-SERRANO, S. M.; REIG, F.; LATORRE, B. Standardized precipitation evapotranspiration index (SPEI) revisited: parameter fitting, evapotranspiration models, tools, datasets and drought monitoring. **International Journal of Climatology**, v. 34, p. 3001–3023, 2014. DOI: 10.1002/joc.3887.

CAMPIOLI, M. et al. Biomass production efficiency controlled by management in temperate and boreal ecosystems. **Nature Geoscience**, v. 8, p. 843–846, 2015. DOI: 10.1038/ngeo2553.

HE, Y. et al. Global vegetation biomass production efficiency constrained by models and observations. **Global Change Biology**, 2019. DOI: 10.1111/gcb.14816. [completar volume e páginas]

CAO, B. et al. Physics-guided deep learning for crop yield estimation. **European Journal of Agronomy**, v. 172, 127850, 2026. DOI: 10.1016/j.eja.2025.127850.

FARIAS, J. R. B.; ASSAD, E. D.; ALMEIDA, I. R.; EVANGELISTA, B. A.; LAZZAROTTO, C.; NEUMAIER, N.; NEPOMUCENO, A. L. Caracterização de risco de déficit hídrico nas regiões produtoras de soja no Brasil. **Revista Brasileira de Agrometeorologia**, v. 9, n. 3, p. 415–421, 2001.

HAYES, F. J. et al. Intraspecific variation in soy across the leaf economics spectrum. **Annals of Botany**, v. 123, p. 107–120, 2019. DOI: 10.1093/aob/mcy147.

KOLLER, H. R. Leaf area–leaf weight relationships in the soybean canopy. **Crop Science**, v. 12, n. 2, p. 180–183, 1972. DOI: 10.2135/cropsci1972.0011183X001200020007x.

LEASOR, Z. T. et al. Utilizing objective drought severity thresholds to improve drought monitoring. **Journal of Applied Meteorology and Climatology**, 2020. [completar]

MAPA. Portarias do Zoneamento Agrícola de Risco Climático para a soja, Paraná, ano-safra 2026/2027. Disponível em: https://www.gov.br/agricultura/pt-br/assuntos/riscos-seguro/programa-nacional-de-zoneamento-agricola-de-risco-climatico/portarias/safra-vigente/parana/PORTN375SOJAPR.pdf.

MCKEE, T. B.; DOESKEN, N. J.; KLEIST, J. The relationship of drought frequency and duration to time scales. In: CONFERENCE ON APPLIED CLIMATOLOGY, 8., 1993. [completar]

PORTES, T. A.; ARAÚJO, B. R. B. Comparison of the allocation of phytomass in soybean and bean and its potential role in biological nitrogen fixation. **Acta Scientiarum. Agronomy**, v. 34, n. 3, p. 285–292, 2012. DOI: 10.4025/actasciagron.v34i3.13942.

PANIGRAHI, S. et al. Assessing the suitability of McKee et al. (1993) drought severity classification across India. **Natural Hazards**, 2024. [completar]

QIAO, S.; WANG, H.; PRENTICE, I. C.; HARRISON, S. P. Extending a first-principles primary production model to predict wheat yields. **Agricultural and Forest Meteorology**, v. 287, 107932, 2020. DOI: 10.1016/j.agrformet.2020.107932.

QIAO, S.; WANG, H.; PRENTICE, I. C.; HARRISON, S. P. Optimality-based modelling of climate impacts on global potential wheat yield. **Environmental Research Letters**, v. 16, n. 11, 114013, 2021. DOI: 10.1088/1748-9326/ac2e38.

SILVA, V. P. R. et al. Calibration and validation of the AquaCrop model for the soybean crop grown under different levels of irrigation in the Matopiba region, Brazil. **Ciência Rural**, v. 48, n. 1, 2018. DOI: 10.1590/0103-8478cr20161118.

TODESCHINI, M. H. et al. Soybean genetic progress in South Brazil: physiological, phenological and agronomic traits. **Euphytica**, v. 215, 124, 2019. DOI: 10.1007/s10681-019-2439-9.

UMBURANAS, R. C. et al. Changes in soybean cultivars released over the past 50 years in southern Brazil. **Scientific Reports**, v. 12, 508, 2022. DOI: 10.1038/s41598-021-04043-8.

WAGLE, P.; XIAO, X.; SUYKER, A. E. Estimation and analysis of gross primary production of soybean under various management practices and drought conditions. **ISPRS Journal of Photogrammetry and Remote Sensing**, v. 99, p. 70–83, 2015. DOI: 10.1016/j.isprsjprs.2014.10.009.
