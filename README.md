# 🚗 Análise de Custos de Manutenção — Mitsubishi ASX 2011/12 (Power BI)

Dashboard interativo desenvolvido em **Power BI** para acompanhamento completo dos custos reais de manutenção, revisões e depreciação de um **Mitsubishi ASX 2011/12 2.0 CVT 4x2 (Gasolina)** no período de **2022 a 2026**.

![Preview do Dashboard](./imagens/dashboard-visao-geral.png)

## 🎯 Objetivo do Projeto
Transformar registros reais de oficinas, peças e revisões em indicadores estratégicos de **TCO (Total Cost of Ownership)**, respondendo:
- Qual o custo total e o custo por quilômetro rodado?
- Qual o peso das manutenções em relação ao valor da Tabela FIPE?
- Quais sistemas do veículo concentram os maiores gastos?
- Qual a proporção entre gastos com **Manutenção** e **Revisão**?

## 🛠️ Tecnologias & Boas Práticas Aplicadas
- **Power Query (ETL):** limpeza, padronização de categorias, tratamento de datas e remoção de registros anteriores à posse do veículo.
- **Modelagem de Dados:** esquema estrela (*Star Schema*) com tabela fato (`fManutencoes`), dimensão de calendário (`dCalendario`) e tabela auxiliar (`dParametros`).
- **DAX:** 13 medidas 100% numéricas (sem uso de `FORMAT()` dentro das fórmulas), com formatação aplicada via *Ferramentas de Medida*.
- **UI/UX:** paleta consistente em azul-petróleo e cinza, cartões de KPI com o novo visual de Cartão, filtros suspensos e hierarquia visual pensada para leitura em 5 segundos.

## 📊 Principais Indicadores (2022–2026)
- **Total Gasto:** R$ 19.384
- **% da FIPE:** 33,59%
- **Custo por KM:** R$ 0,32
- **Depreciação:** R$ 2.291,00
- **Qtd. Lançamentos:** 104
- **Divisão:** 72,33% Manutenção | 27,67% Revisão
