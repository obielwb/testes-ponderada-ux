# Teste de Usabilidade - Visualização de Dados e Sugestão de Algoritmos

## 1. Telas analisadas

**Fluxo Analisado:** Painel de relatórios focado na comparação de algoritmos e exibição da origem de recursos.

**Contexto:** Estas visualizações apresentam os gráficos comparativos entre as abordagens algorítmicas (como o algoritmo SSP) que detalham a origem dos recursos alocados para a ocorrência, dando suporte à decisão operacional e estratégica do operador da central.

![Gráfico Algoritmo SSP](./assets/algoritmo-ssp.png)
*(Figura 1: Representação do desempenho e alocação do Algoritmo SSP)*

![Gráfico de Clusters](./assets/grafico-clusters.png)
*(Figura 2: Visualização de clusters identificando diferentes origens/localizações)*

![Gráficos da Ocorrência](./assets/graficos-ocorrencia.png)
*(Figura 3: Gráficos mostrando  o detalhamento e a distribuição de recursos por ocorrência)*

## 2. Tipo de teste

**Tipo:** Teste de Visualização (Visualização de Dados).

**O que será testado:** A clareza, a eficácia cognitiva e a legibilidade da interface gráfica na hora de apresentar dados complexos. O teste focará na facilidade com que o operador consegue interpretar as comparações entre algoritmos e identificar geograficamente/logicamente a proveniência de cada recurso distribuído.

## 3. Conjunto de perguntas
Organizadas na lógica do funil (do mais amplo ao mais específico):

1. **(Ampla/Aberta):** Ao olhar para essa tela com os painéis e gráficos comparativos, qual é a primeira impressão visual que você tem sobre o que esses dados estão tentando lhe contar?
2. **(Focada na Visualização):** Observando especificamente os comparativos do algoritmo (ex: dados do algoritmo SSP), o que você entende sobre o desempenho sugerido e como isso ajuda na interpretação do cenário?
3. **(Focada na Visualização):** Analisando os demais gráficos que demonstram informações da ocorrência e clusters, como tem sido para você identificar de qual base ou região os recursos estão sendo retirados?
4. **(Direta/Fechada):** O formato visual escolhido (incluindo cores, tamanhos e disposição das legendas nos gráficos) deixa evidente, sem sombra de dúvidas, qual é a origem dos recursos selecionados?
5. **(Direta/Fechada):** Houve alguma informação numérica, legenda ou representação gráfica que lhe pareceu ambígua ou que exigiu muito esforço para ser decifrada?

## 4. Objetivo do teste
O quão rápido e assertivo é o raciocínio do usuário perante os gráficos comparativos, e se as representações de cluster/distribuição conseguem transferir com exatidão do algoritmo para o profissional as origens reais dos recursos que estão empenhados.

## 5. Ação ou entendimento esperado
O usuário deve ser capaz de realizar uma leitura dinâmica e fluida: extrair as vantagens da sugestão algorítmica exposta, compreender o agrupamento e apontar claramente as origens de cada equipamento alocado, tudo a partir da rápida análise dos recursos visuais.
