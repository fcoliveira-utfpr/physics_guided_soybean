# Planejamento v2: física de carbono, de água ou ambas? Aprendizado profundo guiado por física para a produtividade da soja no Paraná

**Responsável:** Prof. Dr. Fabrício Correia de Oliveira (UTFPR – Campus Santa Helena, GAMBI-TEC)
**Documento:** planejamento interno de pesquisa, versão 2 (substitui a v1 em `planejamento.md`, que fica como histórico)
**Gerado em:** 2026-12-19, no modo `plan` do academic-paper (ARS); atualizado no mesmo dia com as decisões do autor (seção 14.1)
**Repositórios relacionados:** `fcoliveira-utfpr/soybean_yield_forecasts`, `aquacrop_ml`, `emulator_crop`, `dados_met` (brdwgd), `agrometeorologiapy`

> **Como ler este documento.** As seções 1 a 12 são o desenho da pesquisa revisado. A seção 13 é o plano do artigo, capítulo por capítulo. A seção 14 registra as decisões do autor e o que ainda está em aberto. Itens marcados com **[verificar]** são referências ou números que ainda precisam ser conferidos na fonte antes de entrar no texto submetido.

---

## 0. O que mudou da v1 para a v2

| # | Mudança | Por que aumenta a chance de publicação internacional |
|---|---|---|
| 1 | Clima pelo `brdwgd` (BR-DWGD v_3.2.4, 1961–2025, 0,1°), sem depender do GEE para o clima | Base reprodutível, com versão fixa e verificação sha256; o revisor pode refazer a extração |
| 2 | Todo o cálculo agrometeorológico pelo `agrometeorologiapy` (ETo FAO-56, VPD, balanço hídrico da cultura, ISNA/WRSI, SPI/SPEI, graus-dia, modelo da Zona Agroecológica) | Uma única implementação testada, versionada e com DOI (Zenodo) para todas as variáveis derivadas |
| 3 | Novo núcleo físico **D (Zona Agroecológica, Doorenbos–Kassam, com $k_y$)** e novo baseline de processo **M6** | Cria um gradiente de complexidade física (D < A/B < C) e permite perguntar *quanta* física é necessária, não só *qual* |
| 4 | Solo: **carbono orgânico do solo anual (MapBiomas Solo, coleção 4 beta, 0–30 cm, 30 m, 1985–2025)** + textura do MapBiomas Solo para a CAD | Solo deixa de ser estático; abre a hipótese H5 (carbono do solo amortece a perda por seca), que é a parte mais nova para a literatura de soja |
| 5 | **Experimento de gêmeos sintéticos (E0)** para testar se os parâmetros físicos são identificáveis | Responde à crítica mais comum a modelos guiados por física: "os parâmetros só absorvem o erro da rede" |
| 6 | Erro em função da **distância de extrapolação** (área de aplicabilidade) | Transforma "extrapola melhor" numa curva quantitativa, em vez de alguns testes deixar-um-fora |
| 7 | **Previsão dentro da safra** em datas fixas (E11) | Valor operacional, exigido por periódicos como *Agricultural and Forest Meteorology* e *Computers and Electronics in Agriculture* |
| 8 | **Pré-registro** das hipóteses, da métrica principal e dos testes (OSF), antes de rodar E2–E4 | Protege contra a acusação de escolha posterior de resultados |
| 9 | Controles contra vazamento de informação (tendência, normalização, SOC) especificados por dobra | Vazamento é a causa mais comum de rejeição de artigos de ML em agricultura |
| 10 | **Um único artigo, completo** (decisão do autor, 2026-12-19). A Fase B vira um teste de transferência externa dentro do mesmo artigo | Evidência mais forte de extrapolação sem abrir um segundo projeto |
| 11 | **$k_y$ por fase calibrado para a soja brasileira (repositório `Ky_br`)** como conhecimento prévio do núcleo D e como referência independente na verificação física | Substitui os valores genéricos da FAO-33 por valores por fase, por região e por solo, obtidos com o CROPGRO-Soybean |
| 12 | **Teste de intervenção (E14)**: respostas contrafactuais (data de semeadura, água suplementar, temperatura, CO₂) comparadas entre ML e híbridos | A tese afirma que a física permite intervir; isso precisa de um experimento próprio |
| 13 | **Interpretação definida antes para os dois resultados possíveis** (híbridos melhores ou empate) | O artigo tem mensagem útil em qualquer cenário |

---

## 1. Contexto e lacuna

A estimativa da produtividade em larga escala depende de modelos de processo, que representam a fisiologia mas exigem muitos parâmetros, e de modelos de aprendizado de máquina, que ajustam bem a amostra de treino mas extrapolam mal para regiões e anos fora dela (KARPATNE et al., 2017; SHEN et al., 2023).

Cao et al. (2026) mostraram, para o trigo na China, que incorporar a física de carbono do PC model (QIAO et al., 2020; 2021) a uma LSTM-CNN reduz o RMSE em testes de extrapolação. Três pontos ficam em aberto:

1. **Qual física.** O modelo de Cao et al. representa só a assimilação de carbono. Na soja do Sul do Brasil, o déficit hídrico é a principal causa de perda. Não se sabe se a física de carbono ajuda onde o fator limitante é a água, nem se uma física de água mais simples já basta.
2. **Quanta física.** Não há comparação entre núcleos físicos de complexidade diferente com as mesmas entradas, partições e orçamento de ajuste.
3. **Se a física é de fato aprendida.** Os parâmetros estimados pela rede raramente são testados quanto à identificabilidade. Sem esse teste, um parâmetro "plausível" pode ser só um termo de ajuste.

A soja no Paraná oferece um caso favorável para testar esses pontos: máscara anual de soja (MapBiomas), ciclo de verão bem definido no EVI, cerca de 25 safras com MODIS, secas severas documentadas (por exemplo, 2008/09, 2011/12 e 2021/22, a confirmar pelos dados) e transição climática Cfa–Cfb dentro do estado (ALVARES et al., 2013).

---

## 2. Pergunta de pesquisa e hipóteses

**Tese (do autor):** modelos guiados por física têm valor porque permitem **interpretar** (parâmetros com significado físico), **intervir** (simular cenários de manejo e de clima com respostas coerentes) e **extrapolar** (manter o desempenho fora da distribuição de treino). Se empatarem com os modelos de aprendizado de máquina, isso mostra que modelos de ML ou IA são tão bons quanto os guiados por física para modelar a produtividade e revelar suas correlações.

**Pergunta central:** em que condições a física de carbono, a física de água ou a combinação das duas melhora a acurácia, a extrapolação, a interpretabilidade e a resposta a intervenções de um modelo de aprendizado profundo para a produtividade municipal de soja?

### 2.1 Os três eixos de valor e como cada um é medido

| Eixo | Pergunta | Experimentos | Hipóteses |
|---|---|---|---|
| Extrapolar | O erro fora da distribuição de treino é menor? | E2, E2b, E3, E4, E7, E13 | H1, H2, H3, H6 |
| Interpretar | Os parâmetros são identificáveis e coerentes com a fisiologia? O modelo revela relações agronômicas (solo × seca)? | E0, E9, E12 | H4, H5 |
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
| H4 | Os parâmetros físicos são identificáveis e variam com o déficit hídrico e a latitude dentro das faixas da literatura | E0, E9 | Recuperação no gêmeo sintético; correlação parcial | Erro de recuperação > 20% ou parâmetros colados nos limites |
| H5 (nova) | Municípios com maior estoque de carbono orgânico do solo perdem menos produtividade sob o mesmo déficit hídrico | E12 | Termo de interação SOC × ISNA reprodutivo, com efeitos fixos de município e safra | Interação não significativa ou de sinal contrário |
| H6 (nova) | O erro dos híbridos cresce mais devagar que o da M4 com a distância de extrapolação | E2, E2b, E3, E13 | Inclinação do erro em função da distância de dissimilaridade | Inclinações iguais (IC sobrepostos) |
| H7 (nova) | Sob intervenções contrafactuais, os híbridos produzem respostas monotônicas e de magnitude compatível com modelos de processo e com o $k_y$ por fase; a M4 viola essas restrições com mais frequência | E14 | Taxa de violações de monotonicidade; erro da resposta em relação à referência de processo; teste de proporções pareado | Taxas iguais entre híbridos e M4 |

A **métrica principal** (pré-registrada) é o RMSE sobre as anomalias destendenciadas em E2. Todas as outras métricas são secundárias.

---

## 3. Objetivos

**Geral:** desenvolver, calibrar e validar modelos de aprendizado profundo guiados por física, com quatro representações físicas de complexidade crescente, para a produtividade municipal de soja no Paraná, e identificar em que condições cada uma melhora a extrapolação, a interpretabilidade e a resposta a intervenções em relação a modelos de aprendizado de máquina e de processo.

**Específicos:**

1. Construir uma base municipal semanal, reprodutível e versionada, de clima (BR-DWGD), variáveis agrometeorológicas derivadas, solo dinâmico (carbono orgânico anual e textura), sensoriamento remoto e fenologia para as safras 2000/01 a 2024/25.
2. Implementar em PyTorch quatro núcleos físicos diferenciáveis: (A) GPP por otimalidade; (B) GPP com estresse hídrico; (C) produtividade da água do AquaCrop; (D) produtividade atingível da Zona Agroecológica com $k_y$ por fase.
3. Testar a identificabilidade dos parâmetros físicos por experimento de gêmeos sintéticos.
4. Quantificar acurácia e extrapolação (espacial, temporal, para outros estados, em secas e em função da distância de dissimilaridade), com validação em blocos e testes entre modelos.
5. Estimar intervalos de previsão calibrados (predição conformal) e avaliar a previsão dentro da safra.
6. Testar se o carbono orgânico do solo modula a resposta da produtividade ao déficit hídrico.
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
| Textura / granulometria | MapBiomas Solo (produto de textura e granulometria; coleção a confirmar) **[verificar]** | 30 m | CAD por função de pedotransferência |
| Solo, alternativa | SoilGrids; PronaSolos | 250 m | Sensibilidade da CAD (E6) |
| Amostras de solo | SoilData (repositório do MapBiomas) | Pontual | Checagem do SOC e da textura nos municípios |
| $k_y$ por fase da soja | **Repositório `Ky_br`** (github.com/fcoliveira-utfpr/Ky_br): ensaio de abrigo móvel virtual com DSSAT 4.8.2 CROPGRO-Soybean, 224 pontos de grade de 1°, safras 2000/01–2023/24, 3 tipos de solo, fases S–R1, R1–R5, R5–R7, R7–R8 (`resultados/nacional_dom/ky.csv` e `ky_com_fatores.csv`) | Ponto de 1° × safra × fase | Valores iniciais e faixas do núcleo D; M6; referência em E9 e E14 |
| NDVI, EVI | MODIS MOD13Q1 / MYD13Q1 | 250 m, 16 dias | Fenologia, entrada da rede |
| FPAR, LAI | MODIS MOD15A2H / MYD15A2H | 500 m, 8 dias | Perda de dossel observado |
| CO₂ | NOAA, Mauna Loa | Anual | P-model |
| ENSO | NOAA ONI | Mensal | Estratificação das safras |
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
- **CAD.** Textura do MapBiomas Solo → umidade na capacidade de campo e no ponto de murcha por função de pedotransferência para solos brasileiros **[verificar qual PTF; por exemplo, as de Tomasella et al. ou a usada no ZARC]**, com o SOC como preditor quando a PTF o aceitar. A CAD do SoilGrids fica como variante no E6.
- **Incerteza.** A página da coleção 4 não informa camadas de incerteza. Conferir no ATBD da coleção 4. Se não houver, a incerteza do SOC entra por perturbação (E6).
- **Citação.** Licença CC BY 4.0. A página não traz DOI; conferir no ATBD a forma de citação recomendada **[verificar]**.

---

## 6. Preparação dos dados

**(i) Agregação espacial.** Igual à v1: só pixels de soja do ano; para FPAR/LAI (500 m), média ponderada pela fração de soja, descartando pixels com fração < 0,5. NDVI e EVI ficam em 250 m, para a fenologia. Os limiares 0,3 e 0,7 entram na análise de sensibilidade (E6).

**(ii) Fenologia.** SOS, POS e EOS pelo limiar de amplitude no EVI suavizado por Savitzky–Golay (eq. 1 da v1), com $f = 0{,}2$ e sensibilidade de 0,1 a 0,5. Checagem cruzada com as janelas do ZARC e com a maturação estimada por graus-dia (`maturity_date`).

**(iii) Filtros.** Sem filtro de produtividade baixa (diferente de Cao et al., 2026). Remoção apenas de inconsistências evidentes. Registrar em tabela suplementar quantos registros cada filtro remove.

**(iv) Passo temporal.** Semanal, comprimento fixo de 22 semanas com máscara.

**(v) Tendência tecnológica, sem vazamento.** Tratamentos T1 (destendenciamento por município), T2 (tendência aditiva ajustada junto com a rede) e T3 (ano como entrada). **A tendência é ajustada só com as safras de treino de cada dobra** e extrapolada para o teste. Ajustar a tendência com a série inteira e depois separar treino e teste é vazamento e infla o desempenho temporal.

**(vi) Normalização por dobra.** Médias e desvios para padronizar as entradas são calculados só no treino de cada dobra.

**(vii) Balanço hídrico.** Diário, FAO-56 (eqs. 2–4 da v1), calculado com `crop_water_balance` e reimplementado em PyTorch para os núcleos B e C.

---

## 7. Núcleos físicos diferenciáveis

### 7.0 Reimplementação do modelo de Cao et al. (2026) sem o código original

O código de Cao et al. (2026) não está disponível. O núcleo A e a arquitetura podem ser **reimplementados** a partir de fontes publicadas, mas não **replicados** de forma exata. O artigo deve usar o termo "reimplementação" e nunca afirmar que reproduz os números de Cao et al.

| Componente | Fonte para reimplementar | Grau de fidelidade |
|---|---|---|
| GPP por otimalidade (P-model) | Equações em Wang et al. (2017) e Stocker et al. (2020); implementações de referência `pyrealm` (Python) e `rpmodel` (R) **[verificar disponibilidade e versão]** | Alto: a versão em PyTorch é testada contra o `pyrealm` com tolerância de 10⁻⁶ |
| Extensão do P-model para trigo (PC model) | Equações publicadas em Qiao et al. (2020; 2021) | Médio: só as partes que não são específicas do trigo; a fenologia é substituída pela da soja |
| Arquitetura LSTM-CNN, perda física, conhecimento prévio | Descrição em Cao et al. (2026): texto, figuras e material suplementar | Médio a baixo: hiperparâmetros e detalhes de pré-processamento não descritos terão de ser escolhidos |

**Procedimento:**

1. **Ler o material suplementar de Cao et al. (2026)** e listar cada escolha descrita (camadas, tamanhos, função de ativação, pesos da perda, faixas dos parâmetros, divisões). Conferir se os **dados** deles estão disponíveis **[verificar declaração de disponibilidade de dados no artigo]**.
2. **Se os dados estiverem disponíveis:** rodar a reimplementação nos dados de trigo deles e comparar com os números publicados. É a melhor evidência de que a reimplementação é fiel. Diferenças até cerca de 10% no RMSE são esperadas e devem ser relatadas.
3. **Se não estiverem:** verificar a fidelidade por coerência: (a) testes unitários da camada física contra o `pyrealm`; (b) o padrão qualitativo das ablações de Cao et al. (ganho maior da física nos testes de extrapolação) deve aparecer também no H-A.
4. **Tabela "Cao et al. (2026) × este estudo"** no material suplementar, com cada escolha marcada como "igual ao artigo", "adaptada para a soja" ou "não descrita, escolhida por nós", com a justificativa.
5. **Pedir o código aos autores** mesmo assim (e-mail ao autor de correspondência) e registrar a data do pedido. Se chegar antes da submissão, rodar a versão original no E2 como checagem.
6. **Ajuste de hiperparâmetros igual para todos.** Como alguns hiperparâmetros do H-A não estão descritos, todos os modelos passam pelo mesmo orçamento de ajuste (seção 8). Isso evita a crítica de que o H-A foi prejudicado por uma reimplementação ruim.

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

Parâmetros previstos por uma sub-rede a partir do clima da safra, da latitude e do SOC: $\beta$, $\varphi_0$, $\eta_L$, $LMA$, $\gamma$, $WP^*$, $HI$, $p$, $k_{y,j}$. Valores iniciais e faixas da literatura de soja, da calibração do AquaCrop-OSPy no Paraná (KELLY; FOSTER, 2021) e do `Ky_br` para $k_{y,j}$ (seção 7.4). Preencher a tabela da v1 (seção 7.4) e acrescentar $k_{y,j}$.

**Restrição de faixa:** saída da sub-rede passada por sigmoide escalonada para a faixa $[\theta_{min}, \theta_{max}]$, mais a penalidade de conhecimento prévio da eq. 12. Registrar a fração de estimativas que fica a menos de 5% dos limites; muitas estimativas nos limites indicam que a faixa ou a física está errada.

### 7.6 Função de perda

Igual à eq. 12 da v1. Os pesos $\lambda$ entram no mesmo orçamento de ajuste de hiperparâmetros de todos os modelos. Para o núcleo D, $\mathcal{L}_{fis}$ é a consistência entre $ET_a$ do balanço e a transpiração implícita na cobertura prevista.

---

## 8. Modelos comparados

| Código | Modelo | Grupo |
|---|---|---|
| M0 | Persistência da tendência (só a tendência tecnológica) | Referência nula |
| M1 | AquaCrop-OSPy calibrado | Processo |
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
| E1 | 5 blocos espaciais contíguos; divisão aleatória só para quantificar a inflação | Sem mudança |
| E2 | Deixar uma mesorregião de fora (10 testes) | Teste da métrica principal |
| **E2b (novo)** | **Transferência externa**: modelos treinados só no Paraná aplicados, sem retreino, a MS, RS, GO e MT | Substitui a antiga Fase B; é o teste mais duro de extrapolação climática |
| E3 | Origem móvel e deixar uma safra de fora, com T1–T3 | Tendência ajustada só no treino |
| E4 | Secas retiradas do treino. Classificação por SPEI-3 no período reprodutivo e ISNA (`agrometeorologiapy`) + anomalia destendenciada | Critério de seca definido antes de olhar os resultados |
| E5 | Ablações | Acrescenta: SOC removido; núcleo D com $k_y$ fixos |
| E6 | Sensibilidade às fontes | Clima: BR-DWGD (ponderado pela soja × média simples) × ERA5-Land × NASA/POWER. Solo: CAD MapBiomas × SoilGrids; SOC do ano × defasado × fixo; SOC perturbado. FPAR/LAI: limiar de fração de soja 0,3 × 0,5 × 0,7 |
| E7 | Curvas de aprendizado (10–100% dos municípios de treino) | Análise por modelo misto, não só visual |
| E8 | Predição conformal por blocos espaciais (80% e 95%) | Relatar cobertura condicional em secas e por mesorregião |
| E9 | Verificação física | Acrescenta: $k_{y,j}$ estimados comparados com o `Ky_br` (por fase, região e solo) e com a FAO-33; SIF como validação independente da GPP |
| E10 | Incorporado ao E14 | — |
| **E11 (novo)** | **Previsão dentro da safra**: séries cortadas em R1, R3, R5 e 30 dias antes da colheita, completadas com a climatologia do BR-DWGD (1991–2020) | Mostra em que fase a física passa a ajudar |
| **E12 (novo)** | **Carbono do solo e seca (H5)**: modelo de painel $\Delta Y_{m,t} = \beta_1 ISNA_{R,m,t} + \beta_2 SOC_{m} + \beta_3 (ISNA_R \times SOC)_{m,t} + \alpha_m + \tau_t + \varepsilon$, e o mesmo contraste nos SHAP/derivadas do melhor híbrido | Dá ao artigo um resultado agronômico, além do resultado metodológico |
| **E13 (novo)** | **Erro × distância de extrapolação**: índice de dissimilaridade no espaço das entradas (área de aplicabilidade, MEYER; PEBESMA, 2021 **[verificar]**) para cada teste de E2, E2b e E3; ajustar erro ~ distância por modelo | Testa H6 com uma curva em vez de 10 números |
| **E14 (novo)** | **Intervenção contrafactual** (ver 9.1) | Testa H7 e o eixo "intervir" da tese |

### 9.1 E14, intervenção contrafactual

Para uma amostra estratificada de municípios-safra do teste (normais, secas e úmidas), cada modelo treinado recebe entradas modificadas e a resposta prevista é comparada com uma referência de processo:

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
- **Tamanho do efeito mínimo de interesse (pré-registrado):** por exemplo, redução de 5% no RMSE das anomalias em E2. Diferenças menores serão descritas como equivalentes, com teste de equivalência (TOST).
- **Pré-registro no OSF** antes de rodar E2–E4 e E12: hipóteses, métrica principal, critério de seca, tamanho de efeito mínimo e testes.

---

## 11. Implementação e reprodutibilidade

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

---

## 13. Plano do artigo (capítulo por capítulo)

**Tipo:** artigo original (IMRaD), único e completo. **Extensão:** cerca de 9.000 palavras no texto principal, com material suplementar para E6, E7 e detalhes dos núcleos. **Periódico:** *European Journal of Agronomy* (decisão 14.1, item 8).

**Fio condutor:** o artigo avalia os modelos guiados por física nos três eixos da tese, sempre contra o mesmo conjunto de modelos de ML e de processo. Cada seção de resultados responde a um eixo; a discussão junta os três e aplica a tabela 2.2.

| Seção | Argumento central | Evidência | Palavras |
|---|---|---|---|
| 1 Introdução | A física em modelos de aprendizado profundo foi testada com física de carbono numa cultura de inverno e julgada só pela acurácia. Para a soja, onde a água limita a produção, falta saber qual física e quanta física são necessárias, e se ela entrega o que promete: interpretar, intervir e extrapolar | Lacunas da seção 1; Cao et al. (2026); Karpatne et al. (2017); Shen et al. (2023) | 1.100 |
| 2 Material e métodos | 2.1 Área e dados; 2.2 Variáveis agrometeorológicas e solo; 2.3 Quatro núcleos físicos e modelos de comparação; 2.4 Desenho de avaliação por eixo; 2.5 Estatística e pré-registro | Seções 4–10 | 3.000 |
| 3.1 Resultados: identificabilidade | Os parâmetros podem ser recuperados? Condição para interpretar o resto | E0 | 300 |
| 3.2 Resultados: extrapolar | Desempenho geral, espacial, temporal, externo e em função da distância; efeito do tamanho amostral | E1, E2, E2b, E3, E7, E13 | 900 |
| 3.3 Resultados: secas e qual física | Água × carbono × ambas × física simples nas safras de seca; ablações | E4, E5 | 600 |
| 3.4 Resultados: interpretar | Parâmetros estimados × `Ky_br` e literatura; importância por fase; carbono do solo modulando a perda na seca | E9, E12 | 700 |
| 3.5 Resultados: intervir | Respostas contrafactuais e violações físicas | E14 | 500 |
| 3.6 Resultados: incerteza e previsão na safra | Cobertura dos intervalos; habilidade de R1 a R7 | E8, E11 | 400 |
| 4 Discussão | (a) o que a física de água acrescenta à de carbono; (b) quando a física simples basta; (c) o que os parâmetros e a interação solo × seca dizem sobre a soja; (d) quando ML basta e quando não basta (tabela 2.2); (e) limitações: produtividade do IBGE, grade climática, SOC beta, referência de processo em E14 | Todos | 1.800 |
| 5 Conclusões | Resposta direta à pergunta central, eixo por eixo | — | 250 |

**Figuras do texto principal (8):** (1) área de estudo e esquema dos quatro núcleos; (2) recuperação de parâmetros (E0); (3) RMSE por modelo e teste com IC, incluindo a transferência externa; (4) erro × distância de extrapolação; (5) erro nas safras de seca e ablações; (6) $k_y$ estimado × `Ky_br` e interação SOC × ISNA; (7) respostas contrafactuais e taxa de violações (E14); (8) habilidade ao longo da safra e cobertura dos intervalos.

**Material suplementar:** E6 (fontes de dados), E7 (curvas de aprendizado completas), equações e testes unitários dos núcleos, tabela de parâmetros, contagem de registros removidos por filtro, pré-registro.

**Seções obrigatórias:** disponibilidade de dados e código, contribuições (CRediT), conflito de interesses, financiamento, declaração de uso de IA, limitações.

### 13.1 Teste de força dos argumentos (pontos fracos previstos e resposta)

| Crítica provável do revisor | Onde está o ponto fraco | Resposta preparada |
|---|---|---|
| "Os parâmetros físicos só absorvem o erro da rede" | Interpretação de E9 | E0 com gêmeos sintéticos; fração de estimativas nos limites da faixa |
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

### 14.2 Ainda em aberto

1. **Número mínimo de semanas válidas** por município-safra (proposta: 18 das 22, ou seja, até 4 semanas mascaradas). Decidir antes do pré-registro, porque muda quantos registros entram, sobretudo nas safras com muitas nuvens.
2. **Guia para autores do *European Journal of Agronomy*:** conferir os limites e ajustar a seção 13.

---

## 15. Cronograma (trimestres)

| Atividade | T1 | T2 | T3 | T4 | T5 | T6 |
|---|---|---|---|---|---|---|
| Pré-registro no OSF (com a tabela 2.2) | X | | | | | |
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

> As referências da v1 continuam valendo (ver `planejamento.md`). Itens com **[verificar]** devem ser conferidos antes do uso.

DE OLIVEIRA, F. C. **agrometeorologiapy**: agrometeorology formulas in Python. Versão 1.6.0. 2026. Software. DOI: 10.5281/zenodo.25064450.

OLIVEIRA, F. C. de. **Ky_br**: coeficiente de resposta da produtividade ao déficit hídrico por fase da soja no Brasil. Repositório de código e dados. GitHub, 2026. Disponível em: https://github.com/fcoliveira-utfpr/Ky_br. **[conferir ano e, se houver, DOI do Zenodo ou do artigo publicado]**

DOORENBOS, J.; KASSAM, A. H. **Yield response to water**. Rome: FAO, 1979. (FAO Irrigation and Drainage Paper, 33).

MAPBIOMAS. **MapBiomas Solo, coleção 4 (beta)**: carbono orgânico do solo, 0–30 cm, 1985–2025. Disponível em: https://brasil.mapbiomas.org/iniciativas-e-produtos/solo/carbono-organico-do-solo/. Licença CC BY 4.0. **[verificar forma de citação no ATBD]**

MEYER, H.; PEBESMA, E. Predicting into unknown space? Estimating the area of applicability of spatial prediction models. **Methods in Ecology and Evolution**, 2021. **[verificar volume, páginas e DOI]**

OLIVEIRA, F. C. de. **brdwgd**: dados meteorológicos diários em grade do Brasil (BR-DWGD, 1961–2025) em Python. Versão 0.2.1. 2026. Software. Disponível em: https://pypi.org/project/brdwgd/.

VAN ITTERSUM, M. K. et al. Yield gap analysis with local to global relevance: a review. **Field Crops Research**, v. 143, p. 4-17, 2013. **[verificar]**

XAVIER, A. C.; SCANLON, B. R.; KING, C. W.; ALVES, A. I. New improved Brazilian daily weather gridded data (1961–2020). **International Journal of Climatology**, v. 42, n. 16, p. 8390-8404, 2022. DOI: 10.1002/joc.7731.
