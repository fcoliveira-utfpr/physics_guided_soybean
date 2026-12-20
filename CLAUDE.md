# physics_guided_soybean

Projeto de pesquisa de Fabrício Correia de Oliveira (UTFPR Santa Helena). Conversar em português.

## Quando o autor disser "siga o projeto"

Significa: retomar o projeto do ponto em que parou, sem pedir que ele explique de novo. Fazer, nesta ordem:

1. Ler `planejamento_v3.md` (plano vigente; v1 e v2 são histórico) e `revisao_escopo.md` (revisão de escopo que fundamenta a introdução). Não reabrir decisões já registradas na seção 14.1 do plano.
2. Ler a seção "Estado atual e próximos passos" abaixo e continuar do primeiro passo não concluído.
3. Antes de rodar algo pesado, conferir a máquina (CPU, GPU, memória, disco) e dizer ao autor o que ela permite.
4. Ao terminar cada passo, atualizar esta seção e o plano (seção 14), para que o próximo "siga o projeto" saiba onde parou.

## Estado atual e próximos passos (atualizado em 2026-12-20)

**Planejamento concluído.** O desenho está fechado em `planejamento_v3.md`: tese, hipóteses H1–H7, dados, núcleos físicos A–D com valores de partida dos parâmetros (seção 7.5.1), experimentos E0–E14, critérios de seca (seção 9.0), regras de decisão (seção 10). Os modelos vão rodar numa máquina diferente da usada no planejamento.

Próximos passos, em ordem:

1. **Ambiente.** Conferir a máquina. Criar ambiente com `uv`: Python ≥ 3.10, `brdwgd==0.2.1`, `agrometeorologiapy==1.6.0`, `pyrealm`, `aquacrop` (AquaCrop-OSPy), `torch`, `optuna`, `earthengine-api`. Fixar versões no `uv.lock`.
2. **Estrutura do repositório** conforme a seção 11 do plano: `data_pipeline/`, `physics/`, `models/`, `experiments/`, `analysis/`.
3. **Piloto, sem conjuntos de teste** (seções 6, 10 e 15 do plano):
   - montar a base do Paraná: IBGE/SIDRA 1612; máscara de soja do MapBiomas; MODIS (EVI, FPAR, LAI) agregado no Google Earth Engine; clima do BR-DWGD via `brdwgd`, ponderado pela fração de soja; carbono e textura do MapBiomas Solo; `Ky_br` por município;
   - contar registros perdidos com 1, 14, 18 e 20 semanas válidas;
   - medir o tempo de um treino e a variação do RMSE da M4 entre sementes, só com dados de treino (define o efeito mínimo da seção 10).
4. **E0, gêmeos sintéticos** (define o limiar da H4b).
5. **Pré-registro no OSF**, com a tabela 2.2 e as regras da seção 10.

Itens em aberto que dependem do autor: estão na seção 14.2 do plano (máquina, pedido de código e dados a Cao et al., guia de autores do European Journal of Agronomy).

## Convenções

- Decisões do autor: um único artigo, completo; periódico European Journal of Agronomy; H5 (carbono do solo × seca) fica no artigo; transferência externa para MS, RS, GO e MT; usar o `Ky_br` (github.com/fcoliveira-utfpr/Ky_br) e citar o repositório.
- O código de Cao et al. (2026) não está disponível: o termo é "reimplementação", nunca "replicação".
- Referências em ABNT. Conferir DOI no Crossref antes de citar; nunca inventar referência.
- Fazer commit e push só quando o autor pedir.
- A pasta `refs/` tem PDFs de artigos com direitos autorais e não vai para o GitHub (o repositório é público). Ela é copiada à mão entre máquinas. O que foi extraído desses PDFs já está no plano (seções 7.0.1, 7.5.1 e 9.0).
