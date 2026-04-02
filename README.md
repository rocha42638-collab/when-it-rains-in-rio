# 🌧️ When It Rains in Rio
### Quando Chove no Rio — Análise do Impacto das Chuvas na Vida do Trabalhador Carioca

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.0-green?logo=pandas)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.8-orange)
![Fonte](https://img.shields.io/badge/Dados-INMET-lightgrey)
![Licença](https://img.shields.io/badge/Licença-MIT-yellow)
![Status](https://img.shields.io/badge/Status-Completo-brightgreen)

---

## 📖 Sobre o Projeto

Este projeto analisa **7 anos de dados meteorológicos reais** (2019–2025) coletados pelo Instituto Nacional de Meteorologia (INMET) em duas estações automáticas dentro do município do Rio de Janeiro:

- **A652** — Forte de Copacabana (Zona Sul)
- **A636** — Jacarepaguá (Zona Oeste)

A análise vai além de simples médias de precipitação. O objetivo central é responder uma **pergunta de negócio concreta**:

> *As chuvas no Rio de Janeiro afetam o trabalhador no horário de rush? E é possível prever o risco de chuva com base em variáveis meteorológicas disponíveis?*

---

## ❓ Perguntas de Negócio

1. Qual a distribuição mensal de chuvas nas duas regiões? Existem diferenças significativas entre Zona Sul e Zona Oeste?
2. A que horas do dia as chuvas são mais intensas? O trabalhador é pego de surpresa?
3. Quais meses concentram mais chuva no horário de rush (7h–9h e 17h–19h)?
4. É possível construir um índice preditivo de risco de chuva para apoiar a decisão de home office?

---

## 📊 Dados Utilizados

| Item | Detalhe |
|---|---|
| Fonte | INMET — Instituto Nacional de Meteorologia |
| Portal | portal.inmet.gov.br/dadoshistoricos |
| Estações | A652 (Forte de Copacabana) e A636 (Jacarepaguá) |
| Período | Janeiro de 2019 a Dezembro de 2025 |
| Frequência | Horária (medições a cada hora) |
| Total de registros | 122.736 linhas |
| Variáveis | Precipitação, temperatura, pressão, umidade, vento, rajada |
| Licença | MIT |

---

## 🔍 Principais Descobertas

### 1. Duas cidades, duas realidades

Jacarepaguá (Zona Oeste) é **30% mais chuvosa** que Copacabana (Zona Sul) na média histórica:

| Estação | Média mensal histórica | Mês mais chuvoso | Mês mais seco |
|---|---|---|---|
| Copacabana (A652) | 94 mm | Abril (164 mm) | Junho (39 mm) |
| Jacarepaguá (A636) | 122 mm | Fevereiro (194 mm) | Junho (45 mm) |

> **Insight:** Abril como mês mais chuvoso em Copacabana surpreende — a maioria associa chuva intensa ao verão (janeiro/fevereiro). O trabalhador da Zona Sul tende a baixar a guarda no outono.

---

### 2. A chuva cai de madrugada — o caos fica para a manhã

A análise horária revelou que o **pico de precipitação ocorre entre 0h e 2h da manhã** — quando a maior parte da população está dormindo. Porém, as consequências (ruas alagadas, árvores caídas, bueiros saturados) se manifestam justamente no horário de rush da manhã.

| Período | Copacabana (A652) | Jacarepaguá (A636) |
|---|---|---|
| Madrugada (0h–4h) | 0.205 mm/hora | 0.231 mm/hora |
| Rush manhã (7h–9h) | 0.131 mm/hora | 0.142 mm/hora |
| Rush volta (17h–19h) | 0.074 mm/hora | 0.138 mm/hora |

> **Insight:** O trabalhador da Zona Oeste leva chuva na ida **e** na volta. Jacarepaguá registra quase o dobro de precipitação no rush da tarde comparado a Copacabana.

---

### 3. Os meses mais críticos para o trabalhador

| Estação | 1º lugar | 2º lugar | 3º lugar |
|---|---|---|---|
| Copacabana (A652) | Abril (0.408 mm) | Outubro (0.259 mm) | Maio (0.237 mm) |
| Jacarepaguá (A636) | Dezembro (0.422 mm) | Fevereiro (0.412 mm) | Novembro (0.347 mm) |

> **Insight:** O trabalhador da Zona Oeste enfrenta chuva intensa no rush exatamente em dezembro e fevereiro — período de festas, volta das férias e início do ano letivo. A cidade está cheia e o caos é ampliado.

---

### 4. Índice Preditivo de Risco de Chuva

Combinando as variáveis com maior correlação com precipitação, foi criado um índice de risco de 0 a 5:

```
Umidade ≥ 85%      → +2 pontos
Rajada ≥ 5.5 m/s   → +2 pontos
Pressão subindo    → +1 ponto
```

**Resultado validado com 122.736 registros reais:**

| Índice | % de horas com chuva | Recomendação |
|---|---|---|
| 0–1 | < 1% | ✅ Vai ao escritório tranquilo |
| 2–3 | 4% a 6% | ⚠️ Leva o guarda-chuva |
| 4–5 | 27% a 30% | 🏠 Aciona o home office |

> **Insight:** Com índice máximo (4–5), a chance de chuva é **30 vezes maior** do que com índice mínimo (0–1). Uma ferramenta simples, construída com dados abertos, que pode apoiar decisões reais de mobilidade urbana.

---

## 🗂️ Estrutura do Projeto

```
when-it-rains-in-rio/
│
├── dados/
│   ├── A652 - 2019.csv ... A652 - 2025.csv   (Forte de Copacabana)
│   └── A636 - 2019.csv ... A636 - 2025.csv   (Jacarepaguá)
│
├── graficos/
│   ├── when_it_rains_in_rio.png               (Precipitação mensal)
│   ├── horario_chuvas_rj.png                  (Análise horária)
│   ├── rush_chuvas_rj.png                     (Impacto no rush por mês)
│   └── indice_risco_chuva_rj.png              (Ferramenta preditiva)
│
├── notebook.ipynb                             (Código completo)
└── README.md
```

---

## 🛠️ Tecnologias Utilizadas

- **Python 3.12**
- **Pandas** — carregamento, limpeza e agregação de dados
- **Matplotlib** — visualizações
- **Kaggle Notebooks** — ambiente de execução na nuvem

---

## 🚀 Como Reproduzir

1. Clone o repositório ou acesse o notebook no Kaggle
2. Os dados estão disponíveis no dataset público **"When It Rains in Rio"** no Kaggle
3. Execute as células em ordem — todo o pipeline está documentado
4. Não é necessário instalar nada — todas as bibliotecas já estão disponíveis no ambiente Kaggle

---

## 🔭 Próximos Passos

- [ ] Incluir estações da Baixada Fluminense e Região Serrana para comparação regional
- [ ] Cruzar dados de precipitação com registros de alagamentos da Prefeitura do Rio (data.rio)
- [ ] Cruzar com dados de atraso do BRT e metrô para quantificar impacto no transporte
- [ ] Desenvolver modelo de machine learning para previsão de risco com maior precisão
- [ ] Criar dashboard interativo com atualização automática via API do INMET

---

## 💡 Aplicações Práticas

Este projeto pode ser útil para:

- **RH e gestores** — definir políticas de home office baseadas em risco climático
- **Prefeitura e órgãos públicos** — identificar períodos críticos para reforço de equipes de emergência
- [ ] **Seguradoras** — modelagem de risco climático urbano
- **Trabalhadores cariocas** — entender melhor os padrões de chuva da sua região

---

## 👤 Autor

**Inácio Rocha**
Analista de Dados em formação | Rio de Janeiro, RJ

[![LinkedIn](https://img.shields.io/badge/LinkedIn-José_Inácio_Rocha-blue?logo=linkedin)](https://www.linkedin.com/in/jos%C3%A9-inacio-da-rocha-filho-4241833bb/)
[![Kaggle](https://img.shields.io/badge/Kaggle-inaciorocha-20BEFF?logo=kaggle)](https://www.kaggle.com/inaciorocha)
[![GitHub](https://img.shields.io/badge/GitHub-rocha42638--collab-black?logo=github)](https://github.com/rocha42638-collab)

---

## 📄 Licença

Este projeto está licenciado sob a licença **MIT** — veja o arquivo LICENSE para detalhes.

Os dados utilizados são públicos e disponibilizados pelo INMET sob domínio público.

---

> *"A chuva cai de madrugada. O caos fica para a manhã."*
> — Conclusão extraída de 122.736 registros meteorológicos do Rio de Janeiro (2019–2025)
