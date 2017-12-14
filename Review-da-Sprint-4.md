# Sumário
<a name="sumario"></a><a name="1."></a>
1. [Resumo](#resumo)
2. [Code Review](#code)
3. [Sugestões do Time Scrum](#sugestões)
4. [Análise do PO](#po)
5. [Análise do SM](#sm)

<a name="resumo"></a><a name="1."></a>
# Resumo
![](https://imgur.com/1qXoIms.png)

<a name="code"></a><a name="1."></a>
# Code Review
Na Sprint 4 foi realizada pela primeira vez o Code Review. Nele, cada dupla teve 5 minutos para apresentar o que foi feito, em questões de código, e as dificuldades apresentadas, os resultados se encontram logo abaixo:

### **1. Thiago Ferreira e Caio**
  - Problemas em realizar comunicação de componentes assíncronas
### **2. Thiago Rafael e Iolane**
  - Deletar usuário realizado
  - Faltou a realização de teste
### **3. Gabriel Ziegler e Filipe**
  - Problemas de comunicação com a nuvem cívica
  - Problemas no entendimento dos critérios de aceitação da estória
### **4. Gabriel Viana e Stefânia**
  - Comunicação com a nuvem cívica realizada com sucesso
  - Edição das checklists feitas com sucesso
###  **5. Gustavo e João**
  - Validação de CPF
  - Testes para as funcionalidades
  - Falta o pop-up de mostrar que o perfil foi atualizado com sucesso
### **6. Matheus e Amanda**
  - TS73 - Conselho - Faltava a realização de testes sobre o conselho
  - TS82 - Autenticação do usuário - Refatoração

<a name="sugestões"></a><a name="1."></a>
# Sugestões do Time Scrum
Logo após o evento de Code Review, o time poderia apresentar sugestões acerca do código apresentado.
O objeto dessas sugestões é verificar como o time visualiza o projeto e quais são as possíveis melhorias que devem ser feitas.

<a name="po"></a><a name="1."></a>
# Análise do PO
Após a avalização das US pelo Product Owner (PO), é perguntado o que o PO pensa sobre o atual estado do projeto e o que ele sugere que deve ser feito em seguida. O que foi dito:

* Falta completar US que estão estão faltando;
* Falta integrar componentes do site;
* Falta fazer deploy da aplicação

<a name="sm"></a><a name="1."></a>
# Análise do SM
Nesta seção, estão as avaliações feitas pelo Scrum Master e a coleta das métricas para a Sprint 4.

## Visão Geral
Na Sprint 4 foram planejadas estórias que não haviam dependência de umas comm a outra, como havia acontecido em sprint anteriores, e uma dupla ficou responsável por realizar tasks que refatoravam algumas funcionalidades e realizava teste de uma componente.

No final da Sprint, dos 42 pontos planejados, apenas 21 foram entregues, isso equivale há duas estórias concluídas (US#90, US#92).

## Burndown

Na imagem abaixo temos o Burndown da sprint 3 onde a linha verde representa os pontos planejados para a sprint, a linha azul representa os pontos executados durante a sprint e a linha amarela representa os pontos de débito contidos na sprint.

![](https://imgur.com/OxpbkT9.png)

Link da imagem: https://imgur.com/OxpbkT9

**Análise:** Ao observar o gráfico é notório perceber que a maior parte das estórias são entregues do meio para o final da Sprint, alguns tiveram dificuldades em mapear os dados que deveriam ser pegos da nuvem para a funcionalidade da aplicação e também em como comunicar dois componentes assíncronos da aplicação.

## Velocity
No gráfico abaixo é possível abstrair o velocity da equipe. Na barra amarela temos os pontos entregues, na barra azul temos os pontos que não foram entregues e em verde os pontos planejados, já a linha amarela representa o velocity, que é a média de pontos que a equipe está conseguindo entregar.

![](https://imgur.com/gcOft82.png)

Link da imagem: https://imgur.com/gcOft82

**Análise: ** Ao analisarmos o gráfico é possível observar que houve uma queda no tocante aos pontos entregues pela Sprint. Portanto, para a Sprint 5 é sugerido que a escolha de pontos planejados seja de acordo com o velocity da equipe, ou seja, por volta de 27,8 pontos.

## Quadro de presença nos Dailys
![](https://imgur.com/ZD8V7rJ.png)

**Observações:** Domingo (15/10) não teve Daily. Sábado (21/10) é o dia em que é realizada a troca de Sprints.

**Análise:** Conforme notado na Sprint anterior, com a falta de participação do daily via o bot do Slack, as reuniões feitas via Discord voltaram a acontece. Algumas faltas aconteceram, porem, pelo menos um membro da dupla estava presente durante o evento, e informava a sua dupla o que havia acontecido.

## Coleta de métricas

### Casos de testes
![](https://imgur.com/wkdiTCX.png)
![](https://imgur.com/7RyQ8Hw.png)
A cobertura de teste aumentou consideravelmente (82%), porem alguns arquivos ainda merecem atenção, sendo esses login, scheduling e alerts. Porém, a cobertura ainda está abaixo da tolerância, que fora descrita do documento de Qualidade.

### Complexidade
![](https://imgur.com/U5ioYD7.png)

A classe de pior complexidade até o momento é a de Checklist, que apresenta dois conteúdos duplicados. 
As demais classes estão no padrão proposto no documento.

### Alinhamento de conhecimento
![](https://imgur.com/N2HH60R.png)

Conforme o andamento do projeto, o alinhamento de conhecimento entre os membros da equipe estão quase estável, porém alguns membros ainda precisam de ajustes com os testes das funcionalidades. 
Para melhorar o déficit em conhecimento de testes, foi planejado um dojo para a próxima Sprint.

### Nível de motivação
![](https://imgur.com/WxbhDuT.png)

A motivação da equipe anda um pouco abalada. 
A ação que será tomada é trabalhar na motivação dos membros.




## EVM

Nas tabelas abaixo estão os dados referentes ao gerenciamento de custos da sprint 4.

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint4-TabelaEVM.png">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint4-TabelaEVM.png)

De acordo com a tabela, o custo planejado e o real, que são equivalentes, é de R$ 3190,16 já o valor agregado corresponde a R$ 1595,08 pois apenas 50% dos pontos planejado foram entregues. Tal projeção é claramente refletida no gráfico abaixo (Valor Planejado vs. Custo Real vs. Valor Agregado - Sprint 4).
Apesar de não ter completa do que foi planejado, é possivel perceber que houve uma estabilização nas entregas e que pode haver melhoria das entregas nas sprints seguintes.

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint4-ValorAgregado.png">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint4-ValorAgregado.png)


Na tabela abaixo temos o gráfico de Índice de Desempenho de Custo vs. Índice de Desempenho de Prazo onde o desempenho é de 0.5 que indica que em relação ao prazo o projeto está atrasado e o custo será mais alto que o planejado.


<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint4-Desempenho.png">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint4-Desempenho.png)


O gráfico abaixo, Variação de custo vs. Variação de prazo - Sprint 4, reforça o dado abstraído do gráfico anterior onde indica que em relação ao prazo o projeto está atrasado e o custo será mais alto que o planejado.

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint4-Variacao.png">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint4-Variacao.png)

