# [Nome do Software]

> TODO: crie um nome para o seu sistema/pipeline preditivo.

## Problema

TODO: descreva o problema de negócio (previsão de falha em equipamentos na Indústria 4.0)
e por que ele importa.

- **Dataset:** `data/manutencao_preditiva.csv` (10.000 registros de sensores)
- **Variável alvo:** `falha_maquina` (1 = falha mecânica, 0 = operação normal)

## Técnicas e Tecnologias Utilizadas

TODO: liste as técnicas aplicadas (EDA, tratamento de nulos, feature engineering,
SMOTE/undersampling, StandardScaler, KNN, Árvore de Decisão, etc.) e as bibliotecas usadas.

## Como Executar

```bash
git clone <url-do-seu-repo>
cd <pasta-do-repo>
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/pipeline_preditivo.ipynb
```

## Estrutura do Repositório

```
.
├── data/
│   └── manutencao_preditiva.csv   # dataset
├── notebooks/
│   └── pipeline_preditivo.ipynb   # pipeline nas 7 fases
├── requirements.txt
└── README.md
```

## Resultado / Veredito Final

TODO: acurácia final do KNN vs Árvore de Decisão e qual modelo você recomenda.

## Melhorias Futuras

TODO: o que você faria diferente ou melhoraria com mais tempo.

## Vídeo de Demonstração

TODO: link do vídeo (Google Drive, modo leitor para qualquer pessoa com o link).
