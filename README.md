# Análise de Desempenho e Detecção de Anomalias em Estudos

Projeto desenvolvido aplicando conceitos de ciência de dados para analisar métricas de estudo (acertos, erros e questões anuladas).

## 🛠️ Tecnologias e Técnicas de Limpeza
Para garantir a integridade da análise, realizei as seguintes etapas de pré-processamento de dados:
- **Limpeza de Estrutura:** Remoção de linhas vazias e registros corrompidos ("-") que não faziam parte das tabelas de dados.
- **Tratamento de Dados:** Conversão de colunas de texto para numérico e preenchimento de valores ausentes (NaN) para garantir que cálculos de percentual não falhassem.
- **Filtros de Qualidade:** Exclusão de linhas sem registro de questões para evitar distorções no gráfico.

## 📊 Principais Observações
A análise revelou:
- **Assuntos Críticos:** Identificação de tópicos com menos de 25% de aproveitamento (ex: Português, 802.15.1, Aprendizado Não Supervisionado), sinalizando a necessidade urgente de revisão teórica.
- **Padrão de Erro:** O modelo identificou que o baixo desempenho está concentrado em tópicos técnicos específicos, não sendo um problema generalizado de volume de questões.

## 🚀 Como visualizar
Você pode visualizar o código completo e a execução dos gráficos no arquivo: `Analise_do_TSE.ipynb` neste repositório.
