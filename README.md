# Projeto-de-Análise-de-Retenção-de-Clientes

Análise de Churn e Retenção de Clientes (Excel & Power BI)
Este projeto consiste em um pipeline de dados completo para análise da rotatividade de clientes. O foco foi transformar uma base bruta com inconsistências em um dashboard estratégico para tomada de decisão.

Ferramentas e Técnicas
Excel: Limpeza de dados e saneamento de registros duplicados/nulos.

Power Query: Automação do processo de ETL (Extração, Transformação e Carga).

Power BI: Criação e visualização do dashboard para obtenção de insights dos dados.

Desafios e Soluções (Data Cleaning)
Durante o desenvolvimento, realizei o tratamento de diversos problemas comuns em bases reais:

Padronização de Strings: Correção de nomes com erros de capitalização via técnicas de tratamento de texto.

Gestão de Valores Nulos: Imputação de valores baseada na média de segmentos (planos) para evitar distorções estatísticas.

Lógica de Status: Criação de uma coluna dinâmica de Status (Ativo/Inativo) baseada na presença de data de cancelamento.

Cálculo de Retenção: Implementação de lógica para calcular o tempo de contrato em meses, tratando dinamicamente clientes ativos (data atual) e inativos.

Insights Gerados
Identificação da taxa de retenção de clientes por região, permitindo focar ações de retenção nas cidades mais críticas.

Visualização do impacto financeiro (faturamento perdido) segmentado por motivo de cancelamento.

Descoberta do tempo médio de vida do cliente antes do cancelamento.
