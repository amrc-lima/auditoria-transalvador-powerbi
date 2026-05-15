# 🚦 Auditoria Financeira de Trânsito: O Fluxo da "Indústria da Multa" (Art. 320 CTB)

👉 [![Acessar Dashboard](https://img.shields.io/badge/Acessar%20Dashboard%20%F0%9F%96%B1%EF%B8%8F-Power%20BI-yellow?style=for-the-badge&logo=powerbi)](https://lnkd.in/dPu8yCQm)

## 📌 O Problema de Negócio
O destino da arrecadação gerada por infrações de trânsito é alvo de constantes questionamentos por parte da população ("indústria da multa"). Contudo, o **Artigo 320 do Código de Trânsito Brasileiro (CTB)** determina que essa receita possui destinação vinculada: ela deve ser reinvestida *exclusivamente* em sinalização, engenharia de tráfego, policiamento, fiscalização e educação de trânsito.

O objetivo deste projeto foi auditar o fluxo de caixa da **Transalvador (2025)** utilizando Dados Abertos para responder: **A prefeitura cumpre a legislação federal no reinvestimento da arrecadação?**

## 🛠️ Arquitetura e Engenharia de Dados
O projeto foi desenvolvido de ponta a ponta utilizando a seguinte esteira:
1. **Extração e Limpeza (ETL no Power Query):** Consumo de arquivos CSV massivos do Portal de Dados Abertos de Salvador. Realizada tipagem de dados, tratamento de nulos, remoção de caracteres de escape e formatação monetária (Fixed Decimal).
2. **Modelagem Relacional (Star Schema):** 
   - Conexão entre as tabelas Fato (`Receitas` e `Despesas`) através de uma Tabela Dimensão (`dCalendario`) gerada via **DAX**.
3. **Métricas e KPIs:** Cálculos de `Total Arrecadado`, `Total Empenhado` e `Total Pago`, ilustrando o ciclo financeiro público (Orçamento vs. Execução).
4. **Data Visualization:** Design de painel executivo com navegação em *Z*, interatividade com Filtros Cruzados (Cross-filtering) e dicas de ferramenta (Tooltips).

## 📊 Principais Insights (Conclusões)
* ✅ **Compliance em Infraestrutura:** A esmagadora maioria do valor empenhado (mais de R$ 130 Milhões) foi alocada no programa *"Ampliação da Rede de Semáforos Inteligentes"*, comprovando o reinvestimento obrigatório em engenharia de tráfego ditado pelo CTB.
* ⚠️ **Gargalo Educacional:** Apesar da determinação legal, os programas voltados a *"Ações Educativas para um Trânsito Seguro"* registraram os menores aportes financeiros, demonstrando um foco da gestão na infraestrutura em detrimento da prevenção.
* 📉 **Sazonalidade de Caixa:** A arrecadação sofre grande variação ao longo do ano, com um vale no primeiro semestre e explosão no segundo (pico em Outubro), exigindo engenharia financeira para honrar os grandes contratos de infraestrutura no início do ano.

## 👤 Autor
Desenvolvido por **Eduardo Américo**, estudante de Sistemas de Informação (UNEB) | Foco em Análise de Dados e Business Intelligence.