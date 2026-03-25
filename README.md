# Auditoria de Performance e Qualidade de Sellers (Olist e-Commerce)

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black)
![Visitantes](https://visitor-badge.laobi.icu/badge?page_id=AndersonParisotto.projeto-auditoria-olist)

## Objetivo do Projeto
Este projeto foi desenvolvido para automatizar a auditoria de mais de **3.000 vendedores** em um ecossistema de marketplace. O foco foi cruzar métricas financeiras, eficiência logística e satisfação do cliente (NPS/Reviews) para gerar uma **Matriz de Auditoria Estratégica**.

---

## Stack Técnica e Competências
* **Linguagem:** Python.
* **Manipulação de Dados:** Pandas (Merges complexos, GroupBy, Agregações).
* **Data Viz:** Seaborn e Matplotlib (Heatmaps de correlação e distribuição de frequência).
* **Engenharia de Recursos:** Criação de métricas de atraso real (Datetime) e funções de classificação de status (`apply` / `lambda`).

---

## Insights Extraídos
1.  **Gargalo de Qualidade:** Identificamos que grandes vendedores (Alto Faturamento) possuem logística ágil, mas notas baixas. Isso indica que o problema reside na **fidelidade do produto** e não no frete.
2.  **Impacto do Atraso:** A correlação negativa de **-0.27** entre atraso e nota prova matematicamente que a demora na postagem é o principal detrator da experiência do usuário.
3.  **Pareto de Vendedores:** Apenas 10% da base concentra o maior risco operacional de suporte (Status Crítico).

---

## Plano de Ação (Business Intelligence)
Com base na análise, o sistema sugere quatro caminhos:
* **Estrelas:** Bonificação e selo de verificação.
* **Atenção (Qualidade):** Auditoria de fotos, descrições e SKUs.
* **Risco (Logística):** Oferta de serviço de Fulfillment (Coleta própria).
* **Crítico:** Suspensão preventiva e treinamento de conformidade.

---

## Como Executar
1. Certifique-se de ter os datasets da Olist (`olist_order_items_dataset.csv`, etc) na pasta raiz.
2. Instale as dependências:
   ```bash
   pip install pandas matplotlib seaborn
