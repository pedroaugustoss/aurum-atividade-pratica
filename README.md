# Case Técnico — Analista de Dados Sênior (RevOps / CX Ops) | Aurum

Análise exploratória, tratamento de qualidade de dados, modelagem analítica e segmentação acionável para retenção e reativação de carteira de contratos jurídicos (**Astrea** e **Themis**).

---

## 1. Contexto e Objetivo

A partir de uma base fictícia com **1.000 contratos** (distribuídos em **750 CPFs únicos**), o estudo responde às cinco frentes propostas no desafio técnico:

1. **Arquitetura e Estruturação da Base:** modelagem em camadas (`raw` e `processed`), definição de chaves primárias/estrangeiras e padronização de identificadores sem exclusão de registros.
2. **Qualidade e Governança dos Dados:** diagnóstico de inconsistências cadastrais, auditoria de regras de negócio e limitações estruturais da base.
3. **KPIs Executivos de CX / RevOps:** indicadores possíveis com a base atual e justificativa técnica para métricas de funil e engajamento que exigem fontes complementares.
4. **Perfil do Churn e Inadimplência:** comportamento por status, plano, UF/região, motivos de cancelamento, tempo de relacionamento e impacto financeiro em MRR e valor de contrato.
5. **Insights Acionáveis para Reativação (CX):** matriz de priorização segmentada para maximizar recuperação de receita dentro da capacidade operacional do time.

---

## 2. Estrutura do Repositório

```text
aurum-atividade-pratica/
├── .gitignore
├── README.md
├── docs/
│   └── Atividade Prática.pdf            # Enunciado original do desafio técnico
├── dados/
│   ├── raw/
│   │   └── base_completa.csv            # Base original (1.000 contratos) sem alterações
│   └── processed/
│       ├── base_completa_tratada.csv    # Validação de padronização de CPF (cpf_padronizado)
│       └── fato_contratos_tratada.csv   # Tabela fato normalizada com chaves e tempo de relacionamento
└── notebooks/
    ├── 01-extracao.ipynb                # Extração, higienização, padronização e regras de qualidade
    └── 02-analise.ipynb                 # Consultas SQL (DuckDB) e Python para KPIs, churn e reativação
```

---

## 3. Arquitetura e Tratamento de Dados (`01-extracao.ipynb`)

* **Preservação Integral:** todos os **1.000 registros** foram mantidos sem exclusões.
* **Chave Primária e Padronização:**
  * `id_contrato_pad` (`LPAD` 4 dígitos, `0001` a `1000`): chave primária da tabela fato, pois um mesmo CPF pode possuir múltiplos contratos.
  * `cpf_pad` / `cpf_padronizado` (`LPAD` 11 dígitos): recuperação de zeros à esquerda em **104 registros** que possuíam 9 ou 10 dígitos.
  * `id_plano_pad` (`LPAD` 2 dígitos): chave de ligação com a dimensão de planos.
* **Tempo de Relacionamento (Tenure):**
  * Data de referência adotada para contratos **Ativos** e **Inadimplentes**: **2026-12-11** (`2026-12-11 - inicio_data`).
  * Para contratos **Cancelados**: `cancto_data - inicio_data`.
  * Intervalos da base: `inicio_data` entre **2021-01-02** e **2026-07-19**; `cancto_data` entre **2021-02-07** e **2026-09-18**.

---

## 4. Auditoria de Qualidade e Limitações para KPIs

* **Consistência de Regras de Negócio:** 0 contratos cancelados sem `cancto_data`, 0 datas de cancelamento anteriores ao início e 0 CPFs com o mesmo plano ativo simultaneamente.
* **Pontos de Atenção na Origem:**
  * **197 CPFs** aparecem vinculados a mais de uma UF ao longo dos contratos (mudança de endereço/filial ou divergência cadastral).
  * `total_valor_contrato` segue razão fixa de `12x` sobre `mrr_mensal` por plano, independentemente da `Periodicidade` (`Mensal`, `Trimestral`, `Semestral`, `Anual`).
  * `cupons_total` aparece zerado em **516 registros** sem dicionário indicando se representa ausência de desconto ou dado não capturado.
* **Limitações para KPIs Executivos (Parte 3):**
  * **Conversão e Ativação:** a base contém apenas contratos fechados (sem dados de leads/oportunidades ou eventos de onboarding/uso do produto), inviabilizando o cálculo direto de conversão de funil e ativação sem cruzar com CRM/telemetria.
  * **Retenção:** sem histórico de faturas pagas/renovações mensais, a análise utiliza **tempo de relacionamento (tenure)** e **distribuição de status** como indicadores de permanência.

---

## 5. Principais Resultados Analíticos (`02-analise.ipynb`)

### Panorama Geral da Carteira (1.000 Contratos)

| Status | Contratos | % Carteira | MRR Mensal | Valor Total Contrato | Mediana Relacionamento |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Cancelado** | 572 | 57,20% | R$ 263.600,00 | R$ 3.163.200,00 | 7,9 meses (241,5 dias) |
| **Ativo** | 363 | 36,30% | R$ 169.900,00 | R$ 2.038.800,00 | 32,8 meses (998,0 dias) |
| **Inadimplente** | 65 | 6,50% | R$ 31.000,00 | R$ 372.000,00 | 33,7 meses (1.025,0 dias) |
| **Total** | **1.000** | **100,00%** | **R$ 464.500,00** | **R$ 5.574.000,00** | — |

### Principais Achados de Churn, Inadimplência e Receita

* **Concentração Geográfica e de Planos:** o Sudeste concentra **45,70%** da base (liderado por **SP** com **26,10%**), e os planos mais contratados são **Themis Essencial** (**21,60%**) e **Astrea Pro** (**21,00%**). Contudo, testes qui-quadrado indicam que o churn não está estatisticamente condicionado isoladamente à UF ($\chi^2 = 37,04, p = 0,9418$) ou ao plano ($\chi^2 = 7,43, p = 0,4912$).
* **Motivos de Cancelamento (572 contratos):** **Concorrentes** (**186 / 32,52%**), **Produto** (**110 / 19,23%**), **Preço** (**103 / 18,01%**), **Migração** (**87 / 15,21%**) e **Outro** (**86 / 15,03%**).
* **Inadimplentes (65 contratos):** maior incidência em **Astrea Pro** (**18 / 27,69%** dos inadimplentes; **8,57%** do plano), **Themis Essencial** (**15 / 23,08%**) e **Themis Enterprise** (**14 / 21,54%**).
* **Impacto Financeiro (Cancelados + Inadimplentes vs. Ativos):** a perda acumulada representa **R$ 294.600,00/mês** em MRR (**1,73x** o MRR ativo de **R$ 169.900,00/mês**), com maior peso absoluto em **Themis Enterprise** (**R$ 150.000,00/mês** vs. **R$ 82.800,00/mês** ativos) e maior proporção relativa em **Themis Essencial** (**2,09x**).

---

## 6. Segmentação Acionável para Campanha de Reativação (CX)

Para priorizar o esforço do time de CX sobre os **572 contratos cancelados**, a base foi estratificada em faixas de retorno e aderência:

1. **Prioridade 1 — Alto Ticket (`Themis Enterprise` e `Astrea Business`):** **205 contratos** representando **R$ 189.600,00/mês** em MRR potencial (mediana de **7,5 meses** de casa) — abordagem consultiva 1:1.
2. **Prioridade 2 — Saída por `Produto` ou `Preço` com `>= 6 meses`:** **132 contratos** (**R$ 65.500,00/mês** em MRR; mediana de **13,3 meses**) — público com histórico de uso que responde a evoluções de produto ou condições comerciais ajustadas.
3. **Prioridade 3 — CPFs Multicontrato com `>= 6 meses`:** **215 contratos** (**R$ 97.700,00/mês** em MRR; mediana de **15,7 meses**) — clientes que já operaram múltiplos contratos no ecossistema (213 CPFs da base possuem 2 a 4 contratos).
4. **Prioridade 4 — Churn Precoce (`< 6 meses`) por `Produto` ou `Concorrentes`:** **128 contratos** (**R$ 60.100,00/mês** em MRR; mediana de **2,3 meses**) — diagnóstico de fricção de onboarding e reoferta guiada.

---

## 7. Como Executar o Projeto

```bash
# Clonar o repositório
git clone https://github.com/pedroaugustoss/aurum-atividade-pratica.git
cd aurum-atividade-pratica

# Instalar dependências
pip install pandas numpy duckdb duckdb-engine jupysql jupyter
```

Execute os notebooks na ordem:

1. `notebooks/01-extracao.ipynb`
2. `notebooks/02-analise.ipynb`