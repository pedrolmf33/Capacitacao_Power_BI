# 🚗 Análise de Vendas e Performance Automotiva (Leilões EUA)

Base utilizada: Vehicle Sales Data <p>

Dashboard interativo desenvolvido em **Microsoft Power BI** para análise executiva, comercial e operacional de transações de veículos em leilões nos Estados Unidos. O projeto abrange todo o ciclo de Business Intelligence: **ETL completo no Power Query (Linguagem M), Modelagem Dimensional (Star Schema), cálculos em DAX com Inteligência de Tempo e Storytelling de Dados**.

---

## 🎯 Objetivos e Perguntas de Negócio

O relatório foi estruturado em **3 páginas interativas** para responder a quatro perguntas centrais de negócio:

1. **Evolução Temporal e Geográfica:** *Como foi a evolução do faturamento e do volume de vendas nos principais estados ao longo do período analisado?*
2. **Mix de Produtos:** *Quais marcas e modelos lideram o volume de vendas e como se comporta a cauda longa do portfólio?*
3. **Fatores de Desvalorização:** *Qual atributo exerce maior impacto negativo sobre o preço de venda e a margem frente à tabela (MMR): o estado de conservação (`Condição`) ou a `Quilometragem`?*
4. **Eficiência Comercial e Regional:** *Qual é o desempenho dos principais vendedores por estado em termos de volume, ticket médio e capacidade de vender acima do valor de mercado?*

---

## 🛠️ Pipeline de ETL e Tratamento de Dados (Power Query)

O tratamento foi estruturado em etapas modulares para garantir integridade, rastreabilidade e performance:

### 1. Camada de Saneamento (`Base_Limpa`)
* **Padronização Estrutural:** Promoção de cabeçalhos, tipagem de dados (textos, números inteiros, decimais e datas), remoção de registros duplicados e tradução dos nomes das colunas para o português.
* **Limpeza de Nulos e Inconsistências:** Remoção de linhas com valores vazios ou inválidos em atributos críticos (`Marca`, `Modelo`, `Versao`, `Carroceria`, `Cambio`, `Cor_Externa`, `Cor_Interna` e `Estado`).
* **Normalização de Texto e Tradução:** Aplicação de *Colocar Cada Palavra em Maiúscula* (`Text.Proper`), limpeza de espaços extras e tradução das categorias de **Marca, Câmbio, Carroceria e Cores** para o português.
* **Tratamento de Datas:** Extração dos primeiros caracteres da string original de data (`Data_Venda`) e conversão para o formato oficial de data.
* **Auditoria de Outliers e Correção Cadastral:**
  * **Quilometragem (`999.999`):** Substituído por `null` por representar falha/limite de leitura de hodômetro (*TMU*), preservando o valor financeiro da venda sem distorcer a média de rodagem.
  * **Preço de Venda (`$ 1`):** Filtragem de registros simbólicos (`Preco_Venda > 1`), mantendo vendas reais de veículos avariados/sucata (`>= $ 100`).
  * **Deduplicação de Vendedor:** Unificação de `Nissan Infiniti Lt` para `Nissan-Infiniti Lt`, consolidando corretamente o ranking de vendas.

### 2. Construção das Dimensões e Chaves Surrogadas (`IDs`)
A partir da `Base_Limpa`, foram geradas tabelas dimensionais via referência com remoção de duplicatas e criação de colunas de **Índice** como chaves primárias:
* **`dLocalidade` (`ID_Estado`):** Lista única dos estados norte-americanos/canadenses presentes nas transações.
* **`dVendedores` (`ID_Vendedor`):** Cadastro único consolidado das empresas vendedoras/leiloeiras.
* **`dVeiculos` (`ID_Veiculo`):** Combinação única das características técnicas do veículo (`Marca`, `Modelo`, `Versao`, `Carroceria` e `Cambio`).
* **`dCalendario`:** Gerada dinamicamente via **Linguagem M** (`List.Dates`) a partir da menor (`MenorData`) e maior data (`MaiorData`) da base, contendo colunas de `Ano`, `MesNum`, `MesNome`, `MesAno`, `Trimestre`, `DiaSemanaNum` e `DiaSemanaNome` em português (`pt-BR`).

### 3. Consolidação da Tabela Fato (`fVendas`)
* **Mesclagem de Consultas (Joins):** Realização de *Left Outer Joins* entre a `Base_Limpa` e as dimensões (`dLocalidade`, `dVendedores` e `dVeiculos`) para importar as chaves estrangeiras (`ID_Estado`, `ID_Vendedor` e `ID_Veiculo`).
* **Enxugamento da Fato:** Exclusão das colunas descritivas redundantes já armazenadas nas dimensões, mantendo na `fVendas` apenas as chaves de relacionamento, o identificador único do carro (`Chassi`) e as métricas (`Condicao`, `Quilometragem`, `Valor_Mercado` e `Preco_Venda`).

---

## ⭐ Modelagem Dimensional (Star Schema)

O modelo foi estruturado no esquema **Estrela (Star Schema)** com relacionamentos `1:N` (um-para-muitos) unidirecionais:
* **`dCalendario[Data]`** $\rightarrow$ **`fVendas[Data_Venda]`** *(marcada oficialmente como tabela de data)*
* **`dLocalidade[ID_Estado]`** $\rightarrow$ **`fVendas[ID_Estado]`**
* **`dVendedores[ID_Vendedor]`** $\rightarrow$ **`fVendas[ID_Vendedor]`**
* **`dVeiculos[ID_Veiculo]`** $\rightarrow$ **`fVendas[ID_Veiculo]`**

---

## 📐 Principais Medidas e Cálculos DAX

Todas as medidas foram centralizadas na tabela dedicada **`_Medidas`** e validadas na **DAX Query View (`EVALUATE` / `SUMMARIZECOLUMNS`)**:

* **Indicadores Base:**
  * `Faturamento Total = SUM(fVendas[Preco_Venda])`
  * `Volume de Vendas = COUNTROWS(fVendas)`
  * `Ticket Médio = DIVIDE([Faturamento Total], [Volume de Vendas], 0)`
  * `Valor Mercado Total = SUM(fVendas[Valor_Mercado])`
* **Eficiência Comercial (Vs. Tabela MMR):**
  * `Diferença vs Mercado (%) = DIVIDE([Faturamento Total] - [Valor Mercado Total], [Valor Mercado Total], 0)`
* **Atributos Físicos e Segmentação (`SWITCH`):**
  * `Condição Média = AVERAGE(fVendas[Condicao])`
  * `Quilometragem Média = AVERAGE(fVendas[Quilometragem])`
  * Coluna calculada `Faixa Condição` utilizando `SWITCH(TRUE(), ...)` e `ISBLANK` para classificar os veículos em **Boa (33-49)**, **Média (17-32)** e **Ruim (1-16)**.
* **Inteligência de Tempo:**
  * `Faturamento Ano Anterior = CALCULATE([Faturamento Total], SAMEPERIODLASTYEAR(dCalendario[Data]))`
  * `Faturamento Acumulado no Ano = TOTALYTD([Faturamento Total], dCalendario[Data])`
  * `Variação YoY (%) = DIVIDE([Faturamento Total] - [Faturamento Ano Anterior], [Faturamento Ano Anterior], 0)`

---

## 💡 Principais Insights Encontrados

* **Concentração Geográfica:** Os estados da **Flórida (`FL`)**, **Califórnia (`CA`)**, **Pensilvânia (`PA`)** e **Texas (`TX`)** concentram a maior fatia do faturamento e volume de leilões.
* **Liderança de Marcas e Modelos:** A **Ford** lidera o volume por montadora (`93.983` unidades), seguida por **Chevrolet** e **Nissan**. Entre os modelos individuais, o **Nissan Altima** (`19.347` unidades) e a **Ford F-150** (`14.474` unidades) ocupam o topo, enquanto dezenas de modelos exóticos/raros empatam na cauda longa com apenas `1` unidade vendida.
* **Impacto da Quilometragem vs. Condição:** A **Quilometragem** apresenta uma curva de desvalorização contínua e acentuada, derrubando o Ticket Médio conforme a rodagem aumenta. Veículos na faixa **Boa (33-49)** são arrematados próximos ou acima do valor de referência MMR, enquanto faixas inferiores sofrem deságio.
* **Perfil da Frota:** Mais de **85%** dos veículos comercializados possuem câmbio automático, com predominância das carrocerias **Sedan** e **SUV**.

---

## 📊 Estrutura das Páginas do Dashboard

1. **Visão Executiva:** KPIs globais, evolução mensal do faturamento com curva acumulada (YTD), ranking de faturamento por estado e Top 5 Modelos e Marcas mais vendidos.

![alt text](image.png)

2. **Qualidade e Vendedores:** Análise comparativa de Ticket Médio e Margem vs. Mercado por Faixa de Condição, gráfico de dispersão (Quilometragem vs. Ticket Médio), matriz hierárquica por Estado/Vendedor e Top 10 Vendedores.

![alt text](image-1.png)

3. **Perfil da Frota e Mapa:** Mapa coroplético de faturamento nos EUA, participação por tipo de câmbio (rosca), evolução mensal por faixa de condição (área empilhada) e distribuição por carroceria (treemap).

![alt text](image-2.png)

---

## 🚀 Como Visualizar o Projeto

1. Baixe o arquivo `.pbix` disponível neste repositório.
2. Abra o arquivo utilizando o **Microsoft Power BI Desktop**.
3. Utilize o **Navegador de Páginas** no cabeçalho superior e os segmentadores de **Estado** e **Ano** para explorar os dados dinamicamente.
