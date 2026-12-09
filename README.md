# 📊 Dashboard NPS

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=white) ![DAX](https://img.shields.io/badge/DAX-333333?style=for-the-badge&logo=powerbi&logoColor=white) ![Power Query (M)](https://img.shields.io/badge/Power%20Query%20(M)-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)

Painel de **satisfação de clientes** baseado no Net Promoter Score (NPS), com tabela calendário criada em linguagem M para facilitar a filtragem por período.

<p align="center">
  <img src="https://user-images.githubusercontent.com/62629414/197898236-f35d3162-947a-494c-b8f7-20f9df65c37c.gif" alt="Dashboard NPS" width="90%">
</p>

## 🔎 O que o dashboard mostra

- NPS médio com farol de status, total de respondentes, promotores, neutros e detratores
- Evolução do NPS mês a mês
- Distribuição de promotores, neutros e detratores por região e por gerente
- Nota média por atributo avaliado (gráfico de radar)
- Nuvem de palavras com o sentimento dos clientes
- Filtros por data, gerente e UF

## 🛠️ Como foi feito

- Tratamento e modelagem dos dados com **Power Query (linguagem M)**
- Medidas e indicadores calculados com **DAX**
- Visuais interativos com filtros e segmentações no **Power BI Desktop**

## 📂 Arquivos

- `Dashboard_NPS.pbix`
- `Data/BASE DE DADOS - SATISFAÇÃO.xlsx`
- `Calendário/script_calendario.txt (script M da tabela calendário)`

## ▶️ Como abrir

1. Instale o [Power BI Desktop](https://powerbi.microsoft.com/pt-br/desktop/) (gratuito).
2. Clone ou baixe este repositório.
3. Abra o arquivo `.pbix`. Se o Power BI pedir, aponte a fonte de dados para as planilhas da pasta do projeto.

---

Feito com :black_heart: por [Ricardo Miliotte](https://www.linkedin.com/in/ricardo-miliotte/)
