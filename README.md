# EcoMetrics | Inteligência ambiental

> Projeto independente de portfólio. Todos os valores, unidades e cenários são sintéticos; não representam nenhuma organização real.

## Objetivo
Demonstrar como consolidar indicadores ambientais mensais, comparar unidades e acompanhar consumo, custos, resíduos e reciclagem.

## Demonstração
Abra `index.html` em qualquer navegador moderno. Os filtros de ano, unidade e tipo recalculam indicadores, séries e tabelas localmente. Não há conexão com sistemas externos.

## Dados
120 registros mensais sintéticos, cinco unidades genéricas, 2024–2025. Água em m³, energia em kWh, massa em kg e custos em reais. A taxa de reciclagem é a razão entre as somas das massas, e não a média dos percentuais individuais. Os valores são simulados, inclusive as tarifas e tendências; não constituem resultados de economia efetiva.

## Reprodução em Power BI
1. Abra um arquivo **novo** no Power BI Desktop. Não utilize um PBIX corporativo.
2. Transformar dados → Nova fonte → Consulta nula → Editor avançado. Cole `PowerQuery.m`, que contém os dados gerados localmente. Renomeie a consulta para `EcoDados` e clique em Fechar e Aplicar. Alternativamente, importe `base_sintetica.csv` com vírgula como delimitador e localidade inglês (EUA) para os valores decimais.
3. Crie as medidas individualmente a partir de `Medidas_DAX.txt`. Ajuste os formatos. Se necessário, troque vírgulas por ponto e vírgula nas funções DAX conforme as configurações regionais.
4. Importe `Tema_EcoMetrics.json` em Exibição → Temas → Procurar temas.
5. Monte cartões com água, energia, resíduos, taxa de reciclagem e custo total. Adicione gráficos de linha com `Mes` no eixo e medidas de água/energia; gráficos de barras por `Unidade` com custo e reciclagem; tabela detalhada por unidade e segmentadores de `Ano`, `Unidade` e `Tipo`. Use o HTML como referência visual.
6. Salve como um novo PBIX ou projeto PBIP e teste os filtros e a atualização. Este pacote não inclui um PBIX compilado nem afirma que o modelo foi executado no Power BI Desktop.

## Publicação
O HTML, CSV, tema e scripts foram criados do zero para este exemplo. Não incluem arquivos, dados, marcas, conexões ou código de sistemas empresariais. Antes de vincular a demonstração ao trabalho profissional, verifique as políticas da empresa e obtenha autorização quando exigida. Não envie arquivos corporativos ou caches do Power BI a repositórios pessoais, mesmo privados.
