# Pipeline Preditivo Completo Aplicado à Indústria 4.0

> Sistema de análise preditiva que antecipa quebras mecânicas em equipamentos de um parque fabril,
> a partir de leituras de sensores, permitindo manutenção preventiva antes da parada de produção.

---

## Problema

Em um parque fabril monitorado por sensores, uma quebra mecânica não prevista **paralisa a linha de
produção inteira**. O custo não é só o conserto: é a parada, a manutenção emergencial, o atraso na
entrega e o risco operacional para quem opera a máquina.

O objetivo deste projeto é **prever a falha antes que ela aconteça**, usando apenas os dados que os
sensores fornecem durante a operação.

- **Dataset:** `data/manutencao_preditiva.csv` — 10.000 registros e 14 colunas de sensores industriais
- **Variável alvo:** `falha_maquina` (1 = avaria detectada | 0 = funcionamento normal)
- **Natureza do problema:** classificação binária supervisionada

### O desafio real dos dados

Dois obstáculos definiram toda a estratégia de modelagem:

| Obstáculo                   | Números                                     | Impacto na estratégia                                                                                               |
| --------------------------- | ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **Desbalanceamento severo** | 96,61% normal (9.661) vs. 3,39% falha (339) | Exigiu SMOTE no treino. Sem isso, o modelo "acertaria" 96,6% prevendo sempre "sem falha" — e não serviria para nada |
| **Valores ausentes**        | 500 nulos (5%) em 4 sensores                | Exigiu imputação pela mediana, mais robusta que a média na presença de outliers                                     |

### Data Leakage — a armadilha do dataset

As colunas `falha_twf`, `falha_hdf`, `falha_pwf`, `falha_osf` e `falha_rnf` registram **a causa
técnica da falha**, preenchida pelo Departamento de Engenharia **depois** que a avaria ocorreu.

Elas foram **deliberadamente excluídas** das variáveis preditoras. Em produção, no instante em que o
modelo precisa fazer a previsão, essa informação ainda não existe. Usá-las produziria um modelo com
métricas excelentes no papel e **inútil na fábrica** — estaria reconhecendo a causa já registrada em
vez de prever o risco.

---

## Técnicas e Tecnologias Utilizadas

### Pipeline em 7 fases

| Fase                         | O que foi feito                                                       | Decisão técnica                                                           |
| ---------------------------- | --------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| **1. EDA**                   | `shape`, `info`, `describe`, nulos, distribuição do alvo + 3 gráficos | Identificou o desbalanceamento e o data leakage                           |
| **2. Data Prep**             | Remoção de duplicatas, imputação de nulos, boxplots de outliers       | **Mediana** em vez de média, por robustez a outliers                      |
| **3. Feature Engineering**   | Criação de `delta_temperatura_k` e `potencia_aproximada`              | Sinais compostos capturam melhor o esforço mecânico que sensores isolados |
| **4. Split + Balanceamento** | `train_test_split` 80/20 com `stratify=y` + **SMOTE só no treino**    | Teste permanece desbalanceado para simular a realidade da fábrica         |
| **5. Escalonamento**         | `StandardScaler` (`fit_transform` no treino / `transform` no teste)   | Aplicado **apenas ao KNN** — a Árvore é imune à escala                    |
| **6. Overfitting**           | KNN com 5 valores de `k` e Árvore com 5 de `max_depth`                | Comparação treino × teste para detectar sobreajuste                       |
| **7. Avaliação**             | Acurácia no teste + recall/F1 da classe crítica                       | Veredito baseado em desempenho e interpretabilidade                       |

### Variáveis criadas (Feature Engineering)

- **`delta_temperatura_k`** = `temperatura_processo_k − temperatura_ar_k`  
  Mede o quanto o processo aquece acima do ambiente — indício de atrito ou sobrecarga térmica.

- **`potencia_aproximada`** = `torque_nm × velocidade_rotacao_rpm`  
  Estimativa relativa do esforço mecânico da máquina (não é potência física exata em watts).

### Por que StandardScaler só no KNN?

O **KNN** classifica medindo **distância** entre pontos. Sem padronização, uma variável de escala
grande (como `potencia_aproximada`, na casa dos 60.000) dominaria o cálculo e abafaria as demais.

A **Árvore de Decisão** não usa distância — ela divide os dados por regras do tipo `variável <= valor`.
Multiplicar uma coluna por 1.000 não muda a ordem dos valores, então não muda onde a árvore corta.
Escalonar seria inútil para ela.

### Stack

| Tecnologia               | Uso                                                     |
| ------------------------ | ------------------------------------------------------- |
| **Python 3.14**          | Linguagem base                                          |
| **pandas / numpy**       | Manipulação e operações numéricas                       |
| **matplotlib / seaborn** | Visualização e gráficos analíticos                      |
| **scikit-learn**         | KNN, Árvore de Decisão, split, StandardScaler, métricas |
| **imbalanced-learn**     | SMOTE para balanceamento                                |
| **Jupyter Notebook**     | Ambiente do pipeline                                    |

### Distribuição da variável alvo

![Distribuição da variável alvo](notebooks/Output_img/eda_distribuicao_variavel_alvo.png)

---

## Como Executar

```bash
# 1. Clonar o repositório
git clone https://github.com/ffegegsgabad/pipeline-preditivo-completo-aplicado-a-industria-40-v2.git
cd pipeline-preditivo-completo-aplicado-a-industria-40-v2

# 2. Criar e ativar o ambiente virtual
python3 -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate

# 3. Instalar as dependências
pip install -r requirements.txt

# 4. Abrir o notebook
jupyter notebook notebooks/pipeline_preditivo.ipynb
```

No notebook, execute **Kernel → Restart & Run All**. O pipeline roda de ponta a ponta sem
intervenção manual.

**Observações:**

- Os caminhos são **relativos** — não é necessário ajustar nada para rodar em outra máquina.
- A pasta `notebooks/Output_img/` é **criada automaticamente** pelo código (`os.makedirs`), e nela os
  gráficos são salvos em alta resolução. Os gráficos também aparecem inline no notebook.
- O `random_state=42` está fixo, portanto os resultados são **reprodutíveis**.

### Estrutura do repositório

```
.
├── data/
│   └── manutencao_preditiva.csv     # dataset (caminho relativo)
├── notebooks/
│   ├── pipeline_preditivo.ipynb     # pipeline completo nas 7 fases
│   └── Output_img/                  # gráficos exportados (criada automaticamente)
├── requirements.txt                 # dependências com versões travadas
└── README.md
```

---

## Resultado e Veredito Final

Comparação dos melhores modelos no **conjunto de teste** (2.000 registros nunca vistos, mantidos
desbalanceados para simular a operação real):

| Modelo                                  | Acurácia   | Recall (falha) | F1 (falha) |
| --------------------------------------- | ---------- | -------------- | ---------- |
| KNN (k=3)                               | 92,75%     | 0,574          | 0,350      |
| **🏆 Árvore de Decisão (max_depth=10)** | **94,75%** | **0,735**      | **0,488**  |

### Veredito: a empresa deve adotar a Árvore de Decisão (`max_depth=10`)

Três razões:

1. **Vence em todos os indicadores** — maior acurácia, maior recall e maior F1 que o KNN.
2. **Detecta mais falhas reais** — captura 73,5% das avarias contra 57,4% do KNN. Em manutenção
   preditiva, deixar uma falha passar (falso negativo) é o erro mais caro.
3. **É interpretável** — suas regras (`se torque > X e desgaste > Y, então risco`) podem ser
   explicadas para a equipe de manutenção. O KNN não oferece esse tipo de justificativa.

### Nota sobre a escolha da profundidade

A árvore **sem limite de profundidade** teve acurácia bruta maior (95,90%), mas com **99,67% de
acurácia no treino** — sinal claro de _overfitting_: ela memorizou os dados de treino. A
`max_depth=10` foi escolhida por manter desempenho superior ao KNN com um gap treino-teste bem menor
(1,3 p.p. contra 3,8 p.p.), sendo a opção **mais estável para implantação real**.

### Por que não avaliar só pela acurácia?

Num dataset com 3,39% de falhas, um modelo que previsse "sem falha" para tudo teria ~96,6% de
acurácia e **não detectaria uma única avaria**. Por isso o **recall da classe de falha** é o
indicador que realmente importa aqui — e é onde a Árvore se destaca.

---

## Melhorias Futuras

- **Tratamento dos outliers** — nesta entrega eles foram _identificados_ via boxplot, mas não
  tratados. Vale avaliar se são ruído de sensor ou condições reais de operação extrema antes de
  decidir entre removê-los ou mantê-los.
- **Testar Random Forest** — a Árvore de Decisão é a base de algoritmos mais avançados como o Random
  Forest, que tende a superar uma árvore única mantendo boa interpretabilidade.
- **Deploy do modelo** — é a última etapa do pipeline de Machine Learning: expor o modelo via API
  para consumo em tempo real pelos sensores da linha de produção.

---

## Vídeo de Demonstração

🎥 **[Vídeo de Demonstração — Google Drive](https://drive.google.com/drive/folders/1WfpPPdzWtaO6fae9yPeIYIE0tVwO8W4H?usp=sharing)**

---

## Autor

**Rian Gomes Frances**  
Projeto Avaliativo — Módulo 1 | Desenvolvimento de IA para Análise Preditiva  
SESI/SC · SENAI/SC — 2026
