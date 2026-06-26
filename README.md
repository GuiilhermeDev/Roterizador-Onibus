# 🚌 Roterizador de Ônibus Corporativo

Sistema de otimização de rotas de transporte para colaboradores com interface web.

## Funcionalidades

- Upload de planilha Excel com dados dos colaboradores
- Divisão automática em 2 rotas (um ônibus cada)
- Máximo de 10 paradas por ônibus
- Raio configurável para ponto de parada (padrão: 2 km)
- Mapa interativo com visualização das rotas
- Link direto para o Google Maps com as paradas
- Classificação automática de colaboradores "Fora de Rota"
- Relatório Excel detalhado com todas as informações

## Instalação

### 1. Instalar Python
Certifique-se de ter Python 3.10+ instalado: https://python.org

### 2. Abrir terminal na pasta do projeto
```
cd C:\Users\guilh\Documents\2026\Roterizador
```

### 3. Criar ambiente virtual (recomendado)
```
python -m venv venv
venv\Scripts\activate
```

### 4. Instalar dependências
```
pip install -r requirements.txt
```

### 5. Executar o sistema
```
streamlit run app.py
```

O sistema abrirá automaticamente no navegador em: http://localhost:8501

---

## Formato da Planilha de Entrada

A planilha Excel deve conter as seguintes colunas (nomes em minúsculo):

| nome         | matricula | latitude   | longitude   |
|--------------|-----------|------------|-------------|
| João Silva   | 001       | -16.68000  | -49.25000   |
| Maria Santos | 002       | -16.69500  | -49.27000   |

> Baixe o modelo clicando em **"Baixar Modelo"** na interface.

---

## Configurações (Barra Lateral)

| Parâmetro | Descrição | Padrão |
|-----------|-----------|--------|
| Latitude/Longitude da empresa | Ponto de origem dos ônibus | Goiânia |
| Raio máximo do ponto (km) | Distância máxima que o colaborador caminha até o ônibus | 2.0 km |
| Máx. paradas por ônibus | Limite de paradas por rota | 10 |
| Velocidade média | Usada para calcular tempo estimado | 40 km/h |

---

## Relatório Excel Gerado

O arquivo `relatorio_rotas.xlsx` contém 5 abas:

1. **Resumo** — Métricas gerais + links do Google Maps
2. **Ônibus 1** — Paradas detalhadas com colaboradores
3. **Ônibus 2** — Paradas detalhadas com colaboradores
4. **Todos os Colaboradores** — Status de cada colaborador
5. **Fora de Rota** — Colaboradores não atendidos

---

## Estrutura do Projeto

```
Roterizador/
├── app.py                  # Interface Streamlit
├── requirements.txt        # Dependências Python
├── README.md               # Este arquivo
└── utils/
    ├── __init__.py
    ├── router.py           # Algoritmo de otimização de rotas
    ├── map_utils.py        # Geração de mapas e links Google Maps
    └── excel_report.py     # Geração do relatório Excel
```
