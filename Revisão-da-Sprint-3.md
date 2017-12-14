Data|Versão|Descrição|Autor
-----|------|---------|-------
06/11/2017|0.1|Criação do documento na wiki|[Iolane Andrade](https://github.com/IolaneAndrade)  
07/11/2017|0.2|iniciando algumas análises |[Iolane Andrade](https://github.com/IolaneAndrade) 

# Resumo

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint3-TabelaDeEstoriasAceitas.png">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint3-TabelaDeEstoriasAceitas.png)

<p align="justify"> A sprint 3 previa grande esforço para sanar atrasos das sprints passadas. Uma grande dificuldade identificada com base nas sprints anteriores estava ligada principalmente a integração com a Nuvem Cívica, logo, foram planejadas duas reuniões ao longo da semana, uma com o objetivo de concluir a divida de pontuação do Product Backlog, que estava atrasada, e a outra com o intuito de realizar um Super-pareamento com a intenção de compartilhar conhecimento sobre a comunicação com a Nuvem Cívica. Também estava previsto uma atividade de code review sugerido pelo SM da sprint 2. Alguns problemas, como tempo e comunicação, durante a sprint levaram com que apenas a reunião de pontuação do Product Backlog ocorresse.</p>

# Problemas e soluções encontrados durante a sprint

## US#77
Responsáveis: Filipe e Matheus.

### Quais os problemas enfrentados? 
* Dificuldade inicial para comunicação com a nuvem; 
* Dificuldades com mock para testes.

### Quais as soluções encontradas? 
* Criação de novos tipos de postagem;
* Pareamentos para pensar em estratégias de como solucionar o problema; 
* Estudar testes.

## US#59 e 61
Responsáveis: Thiago Felix e João

### Quais os problemas enfrentados?
* Os dados do usuário não estavam sendo salvos na hora do login, o que atrapalhou o desenvolvimento de uma das estórias;
* Teste Http.

### Quais as soluções encontradas? 
* A parte de login foi refatorada;
* Mock.

## US#76
Responsáveis: Gabriel Ziegler e Caio
### Quais os problemas enfrentados?
* Detectar mudança de valor de uma variável de um service em um component.
### Quais as soluções encontradas? 
* Nenhuma solução foi encontrada para esse problema, procuramos o time de MDS e o coach de MDS e diversos sites que falavam de diferentes abordagens, mas nenhuma funcionou.

## US#46
Responsáveis: Stefania e Amanda
### Quais os problemas enfrentados? 
* Fazer os testes.
### Quais as soluções encontradas? 
* descobrir como se faziam os testes http, services, etc.

## US#60
Responsáveis: Iolane e Gabriel Viana
### Quais os problemas enfrentados? 
* As imagens são salvar em base64 e uma imagem gera por volta de 40 mil caracteres, entretanto na nuvem cabem postagens de 4 mil caracteres. Isso inviabilizou a conclusão da US.
### Quais as soluções encontradas? 
* Abrir uma [issue](https://github.com/AppCivicoPlataforma/AppCivico/issues/88) e entrar em contato com os responsáveis pela Nuvem Cívica e tentar flexibilizar o espaço.

# Sugestões do Time Scrum

* Atualizar documentos na wiki;
* MDS precisa estar mais envolvido com a metodologia;
* GPP: Atualizar EVM;
* Necessidade de treinamento/dojo de testes;
* Selecionar membros de MDS para auxiliar os trabalhos do Scrum Master e PO.
* Estudar forma de modelagem dos dados para enviar uma checklist completa, com imagens e textos, para a Nuvem Cívica;
* Abrir issue para debater sobre o espaço fornecido pela Nuvem Cívica;

# Análise do SM

Nesta seção, estão as avaliações feitas pelo Scrum Master e a coleta das métricas para essa sprint.

## Burndown

<p align="justify"> Na imagem abaixo temos o Burndown da sprint 3 onde a linha verde representa os pontos planejados para a sprint, a linha azul representa os pontos executados durante a sprint e a linha amarela representa os pontos de débito contidos na sprint.</p>

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/sprint3-burndown.png">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/sprint3-burndown.png)

<p align="justify"><b> Análise: </b> Ao observarmos o gráfico é possível concluir que os pontos planejados só são entregues ao final da sprint, provavelmente as dificuldades com a tecnologia, principalmente testes, e a integração com a Nuvem Cívica influenciem nessas entregas tardias. <br>

<b> Ação a ser tomada: </b> Dojo de testes.</p>

## Velocity

<p align="justify"> No gráfico abaixo é possível abstrair o velocity da equipe. Na barra amarela temos os pontos de débito contidos nas sprints, na barra azul temos os pontos planejados na sprint e em verde os pontos entregues, já a linha vermelha representa o velocity, que é a média de pontos que a equipe está conseguindo entregar.</p>

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint3-Velocity.png">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint3-Velocity.png)

<p align="justify"> Ao analisarmos o gráfico é possível observar um grande gargalo entre os pontos planejados e os pontos entregues por sprint, entretanto, também podemos observar uma melhora da produtividade do time.
Logo, para a sprint 4 é sugerido que a escolha de pontos planejados seja de acordo com o velocity da equipe, ou seja, por volta de 29,5 pontos.</p>

## Quadro de presença nos Dailys

<p align="justify">Durante a sprint 3 foi utilizado uma app no Slack para a execução do daily. O intuito do uso dessa ferramenta foi a redução das faltas nos dailys, entretanto não se mostrou muito efetivo, pois o time tinha 6 horas para responder ao bot, mas alguns não respondiam ou quando respondiam procuravam ser bem sucintos. Outro problema encontrado foi a falta de interação do time, pois, por mais que os dados de todos ficassem disponíveis para todo o time, poucos tinham interesse em ler o resultado do daily.</p>

<a href="https://imgur.com/KmSoTuN"><img src="https://i.imgur.com/KmSoTuN.png" title="source: imgur.com" /></a>

Abaixo está a tabela de presença dos dailys da sprint 3, onde o vermelho indica falta e o verde indica presença.

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint3-PresencaDailySprint3.png">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint3-PresencaDailySprint3.png)

## Coleta de Métricas

### Cobertura de Código

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/sprint3-cobertura.png">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/sprint3-cobertura.png)

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint3-coberturaCodigo.png">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint3-coberturaCodigo.png)

Abaixo temos os nomes dos arquivos que merecem atenção devida a baixa cobertura de código.
Lista de arquivos que estão em vermelho na imagem acima:
* src/app/council-group/create
* src/app/layouts/alert
* src/app/user/login

<p align="justify">
O arquivo com maior complexidade da sprint foi o PostService com complexidade 27. A complexidade 27 significa que as funções deste componente possui listas longas de parâmetros e isso dificulta o seu uso e é mais pesada para testar. </p>

<a href="https://imgur.com/9GwTVin"><img src="https://i.imgur.com/9GwTVin.png" title="source: imgur.com" /></a>

<a href="https://imgur.com/d1Nv2TG"><img src="https://i.imgur.com/d1Nv2TG.png" title="source: imgur.com" /></a>

## Alinhamento de Conhecimento

Abaixo estão as atualizações dos quadros de conhecimento durante a sprint 3.

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/sprint3-quadroConhecimento.png">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/sprint3-quadroConhecimento.png)

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/sprint3-quadroconhecimento-media.png">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/sprint3-quadroconhecimento-media.png)


<p align="justify"> Ao analisarmos os quadros é possível notar que o conhecimento em relação a testes continua sendo uma preocupação, pois afeta as entregas por falta de cobertura  aceitável. <br>
A média de conhecimentos continua semelhante ao da sprint 2 e o dojo de testes continua sendo uma sugestão para a próxima sprint. </p>

### Quadro de Sentimentos 

O quadro de sentimentos não foi coletado durante a sprint 3 pois houve pouca aderência e os dados eram insuficientes para realizar uma análise confiável.

## EVM

Nas tabelas abaixo estão os dados referentes ao gerenciamento de custos da sprint 3.

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint3-TabelaEVM.png">
	
[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint9-TabelaEVM.png)

De acordo com a tabela, o custo planejado e o real, que são equivalentes, é de R$ 3190,16 já o valor agregado corresponde a R$ 1686,75 pois apenas 52.87% dos pontos planejado foram entregues. Tal projeção é claramente refletida no gráfico abaixo (Valor Planejado vs. Custo Real vs. Valor Agregado - Sprint 3).
Apesar de não ter completa do que foi planejado, é possivel perceber que houve uma estabilização nas entregas e que pode haver melhoria das entregas nas sprints seguintes.

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint3-ValorAgregado.png">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint3-ValorAgregado.png)

Na tabela abaixo temos o gráfico de Índice de Desempenho de Custo vs. Índice de Desempenho de Prazo onde o desempenho é de 0.528 que indica que em relação ao prazo o projeto está atrasado e o custo será mais alto que o planejado.

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint3-Desempenho.png">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint3-Desempenho.png)

O gráfico abaixo, Variação de custo vs. Variação de prazo - Sprint 3, reforça o dado abstraído do gráfico anterior onde indica que em relação ao prazo o projeto está atrasado e o custo será mais alto que o planejado.

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint3-Variacao.png">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint3-Variacao.png)

