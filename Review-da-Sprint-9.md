# Sumário
<a name="sumario"></a><a name="1."></a>
1. [Resumo](#resumo)
2. [Code Review](#code)
3. [Sugestões do Time Scrum](#sugestões)
4. [Análise do PO](#po)
5. [Análise do SM](#sm)

<a name="resumo"></a><a name="1."></a>
# Resumo
![](https://imgur.com/HsU4pHv.png)

<a name="code"></a><a name="1."></a>
# Code Review

## User Stories:

### US#60 - Adicionar imagens da checklist 
* Responsáveis: Stefânia e Caio 
* Não entregue
* Débito
* 13 Pontos
* Problemas encontrados:
  - Não conseguiram pegar o código da postagem e do conteúdo
  - Só foi criado o botão de enviar imagem
  - Compromissos de outras matérias
* Soluções encontradas:
  - Utilizar biblioteca

### US#76 - Associar escola com checklist
* Responsáveis: Gabriel Viana e Gabriel Ziegler
* Débito
* Não entregue
* 13 pontos
* Problemas encontrados:
  - Confundiu a atribuição de task com us

### US#91 - Visualizar checklist preenchida 
* Responsáveis: Iolane e Thiago Rafael
* Débitos
* Não entregue
* 8 pontos
* Problemas encontrados:
  - Problemas pessoais durante a sprint impedindo o pareamento

## Tasks:

### TS#156 - Edição checklist 
* Responsáveis: Thiago Ferreira e Filipe 
* Não entregue
* Problemas encontrados:
  - Dificuldade de fazer o parser do json para gerar a página de edição
  - Json sendo transformado em json dentro de json
* Soluções encontradas:
  - Não foram solucionados os problemas

### TS#153 - Ajustar alertas 
* Não entregue
* Amanda e Gustavo
* Problemas encontrados:
* Não teve pareamento
* Ninguém trabalhou na task
* Soluções encontradas:
  - Não foram tomadas ações corretivas

### TS#152 - Validar campos agendamento 
* Não entregue
* Thiago Ferreira e Filipe Dias
* Problemas encontrados:
  - Não teve pareamento
  - Ninguém trabalhou na task
* Soluções encontradas:
  - Não foram tomadas ações corretivas

### TS#144 - DEPLOY 
* Pendente
* Problemas encontrados:
  - O firebase está bloqueando as solicitações HTTP. Talvez será necessário refatorar vários métodos do sistema para aceitar o firebase, ou, mudar o host de deploy.

### TS#XX - Ajustar o salvamento de checklists para preencher depois 
* Não entregue
* Matheus e João
* Problemas encontrados:
  - O pareamento só foi possível no final da sprint, devido a compromissos de outras matérias.
  - A dupla priorizou corrigir outra task que estava atrapalhando todas as outras US e TS, dos testes.

### TS#165 - Corrigir testes da profile component 
* Aceito
* Matheus e joão
* Problemas encontrados:
  - Foi difícil encontrar a origem dos erros nos testes, pois aparentemente quebravam em outros testes.
* Soluções:
  - Foi sendo comentado diversos testes até descobrir a origem dos erros. Logo, rapidamente os erros foram corrigidos.

<a name="sugestões"></a><a name="1."></a>
# Sugestões do Time Scrum
Logo após a realização do evento de Code Review, o time poderia apresentar sugestões referente ao código apresentado. O objeto dessas sugestões é verificar como o time visualiza o projeto e quais são as possíveis melhorias que devem ser feitas.

<a name="po"></a><a name="1."></a>
# Análise do PO
Após a avalização das atividades realizadas na sprint pelo PO, foram priorizadas a seguinte atividade para a entrega final :
* Falta fazer deploy da aplicação
* Salvar o estado de preenchimento de uma checklist
* Visualizar checklists preenchidas

<a name="sm"></a><a name="1."></a>
# Análise do SM
Nesta seção, estão as avaliações feitas pelo Scrum Master e a coleta das métricas para a Sprint 9.

## Visão Geral
Na Sprint 9 foram planejadas estórias que estavam como débido de outras sprints assim como tasks que melhoravam a qualidade da aplicação.

Como havia acontecido em sprints anteriores, algumas duplas ficaram responsáveis por realizar tasks que refatoravam algumas funcionalidades e realizava teste de uma componente, e outras duplas com estórias.

No final da Sprint, dos 34 pontos planejados, nenhuma estória foi entregue.

## Burndown

Na imagem abaixo temos o Burndown da sprint 9 onde a linha verde representa os pontos planejados para a sprint, a linha azul representa os pontos executados durante a sprint e a linha amarela representa os pontos de débito contidos na sprint.

![](https://imgur.com/XiKB1E0.png)

Link da imagem: https://imgur.com/XiKB1E0

**Análise:** Ao observar o gráfico percebe-se que as estórias não foram entregues em nenhum momento da Sprint, alguns tiveram dificuldades em encontrar uma maneira de enviar o que era proposto na estoría para a nuvem cívica, outros membros tiveram problemas pessoais, e grande parte do time estavam fazendo provas finais de outras matérias.

## Velocity
No gráfico abaixo é possível abstrair o velocity da equipe. Na barra amarela temos os pontos entregues, na barra azul temos os pontos que não foram entregues e em verde os pontos planejados, já a linha amarela representa o velocity, que é a média de pontos que a equipe está conseguindo entregar.


![](https://imgur.com/1ylDi8H.png)

Link da imagem: https://imgur.com/1ylDi8H

**Análise: **  Ao analisarmos o gráfico é possível observar que houve uma queda brusca na entrega de funcionalidades na Sprint.

O velocity foi bem abaixo do esperado para o final da Sprint 9.


## Quadro de presença nos Dailys
![](https://imgur.com/ZNRbFae.png)

**Observações:** Domingo (15/10) não teve Daily. Sábado (21/10) é o dia em que é realizada a troca de Sprints.

**Análise:** Conforme notado, a participação do daily ficou um pouco comprometida pelo fim do semestre. Entretanto, sempre que possivel pelo menos um membro da dupla estava presente durante o evento, e informava a equipe o que estava sendo desenvolvido e avisava a sua dupla o que havia acontecido.

## Coleta de métricas

### Casos de testes
![](https://imgur.com/I1Dyvrb.png)

![](https://imgur.com/Jdz4A7E.png)

A cobertura de teste aumentou, passando do esperado no documento de qualidade (93%), porem um ainda merece atenção, sendo esse login, que se encontra abaixo do esperado de cobertura de teste. 

### Complexidade
![](https://imgur.com/vRMi2Oh.png)

A classe com a maior complexidade até o momento é a de Deletar um conselho, que apresenta dois conteúdos duplicados e uma função com muitos parâmetros. As demais classes estão no padrão proposto no documento.

### Alinhamento de conhecimento
![](https://imgur.com/IyeBmtJ.png)

Pelo quadro, nota-se que a equipe obteve um certo nivelamento no tocante ao conhecimento das tecnologias utilizadas durante o projeto.

### Nível de motivação
![](https://imgur.com/grle2DR.png)

A motivação da equipe anda um pouco abalada devido ao cansaço do fim de semestre.

## EVM
Nas tabelas abaixo estão os dados referentes ao gerenciamento de custos da sprint 5. 

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint9-TabelaEVM.png">
	
[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint9-TabelaEVM.png)

Na Sprint 9 temos um valor agregado de R$0.00, o que significa que nenhum ponto foi concluído para alcançar o custo planejado, de R$3,190.16. A seguir podemos ver o gráfico de Valor Planejado vs Custo Real vs Valor Agregado até a Sprint 9.

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint9-ValorAgregado.png">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint9-ValorAgregado.png)

Como podemos observar no gráfico abaixo (Índice de Desempenho de Custo e Índice de Desemprenho de Prazo), ambos ficaram em R$0.00. O que remete ao atraso e ao custo maior do que o planejado.

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint9-Desempenho.png">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint9-Desempenho.png)

E, mais uma vez confirmando o atraso e o custo maior que o planejado, temos o gráfico de Variação de Custo e Variação de Prazo da Sprint 9. O valor de ambos está abaixo de 0, mais especificamente -R$3,190.16.

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint9-Variacao.png">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint9-Variacao.png)



