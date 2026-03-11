# Projeto PCP com Cálculo de OEE – Análise de Eficiência Industrial com Power BI

Este repositório contém o projeto de análise de dados desenvolvido para a empresa fictícia **Master Parts**, do ramo de autopeças, com o objetivo de calcular e analisar o OEE (*Overall Equipment Effectiveness*) e seus componentes (Produtividade, Qualidade e Disponibilidade) utilizando **Power BI** e **SQL Server**. O projeto abrange desde a modelagem dos dados até a criação de um dashboard interativo e a resposta a perguntas de negócio.

## 📌 Índice
- [Visão Geral do Projeto](#visão-geral-do-projeto)
- [Objetivos](#objetivos)
- [Fonte de Dados](#fonte-de-dados)
- [Modelagem dos Dados](#modelagem-dos-dados)
- [Métricas Calculadas](#métricas-calculadas)
- [Dashboard](#dashboard)
- [Análises e Respostas](#análises-e-respostas)
  - [Análise Exploratória](#análise-exploratória)
  - [Análise Detalhada](#análise-detalhada)
- [Principais Insights](#principais-insights)
- [Tecnologias Utilizadas](#tecnologias-utilizadas)
- [Como Reproduzir](#como-reproduzir)
- [Recomendações](#recomendações)
- [Conclusão](#conclusão)
- [Autor](#autor)

---

## Visão Geral do Projeto

A **Master Parts** é uma empresa tradicional com 50 anos de mercado, atuando na produção de autopeças para o segmento de reposição. Possui um portfólio de 880 produtos e 51 equipamentos. O diretor industrial solicitou uma avaliação da eficiência geral dos processos internos por meio do indicador **OEE**, que mede a eficácia global dos equipamentos considerando três fatores:

- **Disponibilidade** – tempo em que o equipamento esteve produzindo em relação ao tempo total disponível.
- **Produtividade** (ou Performance) – relação entre a quantidade produzida e a capacidade teórica.
- **Qualidade** – proporção de itens bons em relação ao total produzido.

A expectativa da diretoria era atingir um OEE de **70%** no período de janeiro a julho de 2020.

## Objetivos

- Construir um modelo de dados robusto a partir das bases fornecidas (arquivos ou banco de dados).
- Calcular o OEE e seus componentes para o período analisado.
- Desenvolver um dashboard interativo no Power BI que permita a visualização dos KPIs e a identificação de gargalos.
- Responder a perguntas de negócio tanto em nível agregado quanto detalhado por recurso.
- Identificar falhas na coleta de dados e sugerir melhorias.

## Fonte de Dados

Os dados foram disponibilizados em formato de tabelas relacionais (simulando um banco de dados SQL Server). As tabelas são:

| Tabela | Descrição |
|--------|-----------|
| `dOperador` | Cadastro de operadores (ID, nome). |
| `dOcorrencia` | Cadastro de ocorrências (ID, nome, tipo – parada ou refugo). |
| `dRecurso` | Cadastro de equipamentos (ID, nome). |
| `dProduto` | Cadastro de produtos (ID, nome, quantidade teórica em peças/hora). |
| `fOrdemProducao` | Ordens de produção (ID da OP, datas, ID do produto, quantidade planejada). |
| `fOrdemProducaoLançamentos` | Apontamentos dos operadores (ID da OP, ID operador, ID ocorrência, ID recurso, data/hora início e fim, quantidade produzida, quantidade refugada). |

## Modelagem dos Dados

A modelagem seguiu o conceito de **star schema**, onde as tabelas de dimensão (`dOperador`, `dOcorrencia`, `dRecurso`, `dProduto`) se relacionam com uma tabela fato. Para facilitar a análise, foi criada uma **view no SQL Server** que consolida as informações necessárias para o cálculo do OEE. Essa view reúne:

- ID da OP
- Data de início e fim do apontamento
- ID do recurso, operador, ocorrência e produto
- Quantidades produzida e refugada
- Tempo total de produção (diferença entre fim e início)
- Tempo produtivo (quando não há ocorrência de parada)
- Horas paradas (quando há ocorrência)
- Capacidade teórica (peças/hora do produto) para calcular a quantidade teórica esperada

Além disso, foram incluídos campos calculados como período do dia (com base na hora de início) e mês/ano para facilitar as análises temporais.

No Power BI, a view foi importada e as medidas DAX foram criadas para calcular os indicadores.

## Métricas Calculadas

As fórmulas seguem as definições fornecidas no desafio:

- **Horas Totais** = Soma das horas de produção (diferença entre fim e início de cada apontamento)
- **Horas Produtivas** = Soma das horas de produção **sem** ocorrência de parada (quando `ID Ocorrência` está em branco)
- **Horas Paradas** = Soma das horas de produção **com** ocorrência de parada
- **Quantidade Produzida** = Soma da quantidade produzida
- **Quantidade Teórica** = Soma de (peças por hora do produto × horas produtivas do apontamento)
- **Quantidade Refugada** = Soma da quantidade refugada
- **Produtividade** = `[Quantidade Produzida] / [Quantidade Teórica]`
- **Qualidade** = `[Quantidade Produzida] / ([Quantidade Produzida] + [Quantidade Refugada])`
- **Disponibilidade** = `[Horas Produtivas] / ([Horas Produtivas] + [Horas Paradas])`
- **OEE** = `[Disponibilidade] × [Produtividade] × [Qualidade]`

Todas as medidas foram implementadas como medidas DAX no Power BI.

## Dashboard

O dashboard é composto por **três páginas principais** e **tooltips** interativas:

- **Página 1 – Visão Geral dos KPIs**: exibe os indicadores consolidados, gráficos de OEE por mês e por recurso, além de um resumo das quantidades.
- **Página 2 – Análise de Horas**: foco nas horas produtivas e paradas, com detalhamento por operador, ocorrência, período do dia (AM/PM) e faixa horária.
- **Página 3 – Análise de Produtividade**: destaque para a quantidade produzida por operador e recurso, e produtividade ao longo dos meses e períodos.

As tooltips (última página do PDF de solução) mostram de forma resumida os três principais KPIs ao passar o mouse sobre alguns visuais.

## Análises e Respostas

### Análise Exploratória

| Pergunta | Resposta |
|----------|----------|
| 1. Quais foram os resultados de produtividade, qualidade e disponibilidade? | Produtividade: **85,4%**; Qualidade: **99,8%**; Disponibilidade: **74,2%**. |
| 2. Qual o resultado de OEE no período analisado? | **63,2%** |
| 3. Qual destes itens teve maior impacto negativo? | **Disponibilidade** (74,2%) |
| 4. Qual foi o mês com o melhor resultado de OEE? | **Fevereiro** (67,1%) |
| 5. Quais são as 3 principais ocorrências que geram paradas? | Preparação de Máquina, Controle de Qualidade e Falha do Operador |
| 6. Qual o período do dia com a pior produtividade? | **6h – 12h** (manhã) |
| 7. Quais são os 3 equipamentos com as maiores quantidades produzidas? | Prensa Excêntrica, Serra Automática 02, Tamboreamento |
| 8. A expectativa do diretor industrial foi atendida? | **Não** (esperado 70%, obtido 63,2%) |
| 9. Em termos de coleta de dados, você identificou alguma falha? | **Sim**. Existem registros com recurso "Nenhuma Máquina" ou em branco, totalizando **120,22 mil registros (7%** dos apontamentos). |

### Análise Detalhada

Foco no recurso **Prensa Excêntrica** (maior quantidade produzida):

| Pergunta | Resposta |
|----------|----------|
| 1. Resultados de produtividade, qualidade, disponibilidade e OEE da Prensa Excêntrica. | Prod.: 85,5%; Qual.: 99,6%; Disp.: 80,8%; OEE: **68,8%** |
| 2. Há meses com OEE abaixo do OEE de todo o período (63,2%)? | Sim: **Fevereiro (63,0%)** e **Abril (56,2%)** |
| 3. Qual fator mais prejudicou nesses meses? | **Disponibilidade** |
| 4. Horas de paradas das 3 principais ocorrências nesses dois meses? | Preparação de Máquina: 81,0h; Controle de Qualidade: 65,8h; Falha do Operador: 6,1h |
| 5. Período com mais paradas? | **6h – 12h** |
| 6. Os piores meses em disponibilidade são os mesmos em produtividade? | Sim (fevereiro e abril) |
| 7. Por que julho, mesmo com baixa disponibilidade, não ficou abaixo da média? | A produtividade foi alta (**101,0%**), compensando a disponibilidade. |
| 8. OEE e quantidade teórica sem o grupo das **Serras**? | OEE: 62,9%; Qtd. Teórica: 1,46M |
| 9. OEE e quantidade teórica sem o grupo das **Prensas**? | OEE: 71,2%; Qtd. Teórica: 1,02M |
| 10. OEE e quantidade teórica sem o grupo dos **Tornos**? | OEE: 61,8%; Qtd. Teórica: 1,88M |
| 11. Qual grupo sugere atuar para melhorar o OEE? | **Prensas** – maior impacto negativo e grande volume de produção. |

## Principais Insights

- O OEE geral de **63,2%** ficou abaixo da meta (70%), puxado principalmente pela baixa disponibilidade (74,2%).
- A qualidade é excelente (99,8%), indicando que os refugos não são o problema central.
- As paradas por **Preparação de Máquina** e **Controle de Qualidade** são as principais causas de indisponibilidade.
- O período da manhã (6h–12h) concentra as piores produtividades e mais horas paradas, sugerindo necessidade de revisão de turnos ou procedimentos.
- A **Prensa Excêntrica**, apesar de ser o equipamento mais produtivo, apresenta oscilações relevantes no OEE, com destaque negativo em fevereiro e abril devido à disponibilidade.
- A simulação da remoção de grupos de máquinas mostrou que o grupo das **Prensas** tem o maior potencial de elevar o OEE caso sejam resolvidos seus problemas de disponibilidade (OEE saltaria para 71,2%).
- Há falhas na coleta de dados: cerca de **7% dos apontamentos** não identificam corretamente o equipamento, comprometendo a rastreabilidade.

## Tecnologias Utilizadas

- **SQL Server** – Modelagem e criação da view consolidada.
- **Power BI Desktop** – Desenvolvimento do dashboard e medidas DAX.
- **Power Query** – Transformações adicionais (quando necessário).
- **Git/GitHub** – Versionamento e compartilhamento do projeto.

## Como Reproduzir

1. **Banco de Dados**:
   - Restaure o backup do banco de dados (caso disponível) no SQL Server.
   - Execute o script SQL para criar a view `vw_FatoProducao` (ou similar) que consolida os dados necessários.
2. **Power BI**:
   - Abra o arquivo `.pbix` na pasta `/dashboard`.
   - Verifique a conexão com o banco de dados e atualize as credenciais se necessário.
   - Explore as páginas e medidas.
3. **Dados Alternativos**:
   - Caso não tenha o SQL Server, é possível importar as tabelas CSV (simuladas) e recriar as relações no Power BI, seguindo as instruções do desafio.

## Recomendações

- **Melhorar a coleta de dados**: Eliminar registros com recurso em branco ou "Nenhuma Máquina" garantindo que cada apontamento esteja associado a um equipamento válido.
- **Foco no grupo das Prensas**: Investigar as causas das paradas (Preparação de Máquina e Controle de Qualidade) e implementar ações para aumentar a disponibilidade.
- **Revisar turno da manhã**: Analisar a alocação de operadores, ritmo de trabalho e possíveis interrupções no período das 6h às 12h.
- **Metas desdobradas**: Criar metas intermediárias de redução de horas paradas e aumento de produtividade para atingir os 60% de OEE até o final de 2020 (conforme solicitado pelo líder da Prensa Fricção).

## Conclusão

Este projeto demonstra como a análise de dados pode revelar gargalos e orientar decisões estratégicas na indústria. Através do cálculo do OEE e da construção de um dashboard interativo, foi possível não apenas responder às perguntas de negócio, mas também identificar oportunidades de melhoria nos processos e na qualidade dos dados. O trabalho cumpre o papel do analista de dados em fornecer insights acionáveis para a gestão da produção.

## Autor

**Henrique Araújo**  
[LinkedIn]((https://www.linkedin.com/in/henrique-araujo-analista-de-dados/))
*Analista de Dados | Especialista em Power BI e SQL*
