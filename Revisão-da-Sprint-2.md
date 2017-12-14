# Sumário
<a name="sumario"></a><a name="1."></a>
1. [Sumário](#sumario)
2. [Resumo](#resumo)
3. [Code Review](#code)
4. [Problemas e soluções encontrados durante a sprint](#us-review)
5. [Sugestões do Time Scrum](#team)
6. [Análise do PO](#po)
7. [Análise do SM](#sm)

<a name="resumo"></a><a name="2."></a>
# Resumo

![](https://imgur.com/QDGjYRZ.png)

<a name="code"></a><a name="3."></a>
# Code Review
Por questões de tempo no dia em que é finalizada a Sprint, não foi possível realizar o Code Review. Mesmo assim, seu funcionamento foi planejado e duração definida como 1h.

Nele, cada dupla teria 5 minutos para apresentar o que foi feito, em questões de código. Em seguida, o time poderia apresentar sugestões acerca do código apresentado.

O evento de Code Review está planejado para ocorrer na Sprint 3.

<a name="us-review"></a><a name="4."></a>
# Problemas e soluções encontrados durante a sprint

## #59 - Thiago Félix e Caio:
### Problemas enfrentados:
* Problemas técnicos ao relacionar município e estado;
* Como mostrar dados;
* Problemas com alertas e suas interfaces.
### Soluções encontradas:
* Usar a API do IBGE;
* Usar o ID do conselho;

## #46 e #61 - Gabriel Viana  e Amanda:
### Problemas enfrentados:
* Criação de validação de dados;
* Tempo;
* Testes;
### Soluções encontradas:
* Conversando com o time, algumas questões foram resolvidas

## #60 - Iolane e Filipe:
### Problemas enfrentados:
* Testes;
* Método para converter para imagem para formato base64.
### Soluções encontradas:
* Conseguiu achar um método para conversão para base64.

## #58 - Matheus Oliveira e Thiago Ferreira
### Problemas enfrentados:
* Código já feito se apresentava complexo;
* Criação de testes difícil.
### Soluções encontradas:
* Refatoração de coisas feitas

## #47 - Gabriel Ziegler e Gustavo:
### Problemas enfrentados:
* Problemas com o login que já foi feito;
* Testes
### Soluções encontradas:
* Abrir uma task para corrigir o login.

## #57 - Stefânia e João:
### Problemas enfrentados:
* Questões de tempo;
* Complexidade da checklist.
### Soluções encontradas:
* Refatoração de algumas partes da checklist.

<a name="team"></a><a name="5."></a>
# Sugestões do Time Scrum
As sugestões dadas nessa seção da revisão são feitas por todos os integrantes do time scrum. O objeto dessas sugestões é verificar como o time visualiza o projeto e quais são as possíveis melhorias que devem ser feitas. Essa seção é um artefato de entrada para o planejamento da próxima sprint.

## Sugestões recebidas
* Tentar enviar checklist para a API;
* Atualizar documentos na wiki;
* MDS precisa estar mais envolvido com a metodologia;
* Tentativa de super-pareamento;
* Atualizar Labels do ZenHub;
* Atualizar readme do GitHub;
* GPP: Atualizar EVM;
* Necessidade de treinamento/dojo de testes;


<a name="po"></a><a name="6."></a>
# Análise do PO
Após a avaliação das US pelo Product Owner (PO), é perguntado o que o PO pensa sobre o atual estado do projeto e o que ele sugere que deve ser feito em seguida. O que foi dito:

* Falta completar US que estão estão faltando;
* Falta US de integração com a nuvem;
* O produto ainda não está com cara de um produto de verdade, ele ainda não é navegável.

<a name="sm"></a><a name="7."></a>
# Análise do SM
Nesta seção, estão as avaliações feitas pelo Scrum Master e a coleta das métricas para essa sprint.

## Visão geral
Nessa Sprint 2, existiam algumas US que já haviam sido desenvolvidas na Sprint 1 mas não atenderam à definição de “Done”. Logo, elas foram adicionadas nessa Sprint para que fossem terminadas, totalizando 26 pontos (US#46 e US#47). Porém, no final da Sprint, apenas uma delas foi entregue (US#47).

Foram entregues 39 pontos dos 78 pontos que foram planejados, onde 26 desses pontos eram pendências da Sprint anterior.
Em geral, o Time Scrum considerou a Sprint 2 como bem planejada e sem maiores problemas em sua execução. As US não possuíam dependências que impedissem o andamento e desenvolvimento do projeto.

É possível notar que quando uma US é enviada para o quadro “Testing” no ZenHub, ela fica na seção por muito tempo. Isso, juntamente com as dificuldades citadas por cada uma das duplas, indica novamente a necessidade de melhorar o conhecimento nos testes da plataforma. Várias US não estão sendo entregues por não passarem no requisito de testes.

## Burndown
![](https://imgur.com/IkVfsGV.png)

[Clique aqui para acessar a imagem do Burndown](https://imgur.com/IkVfsGV.png)

**Análise:** O burndown da Sprint 2 está indicando que existem alguns problemas no desenvolvimento das US. Existem algumas possibilidades, como US muito grandes (Necessitando serem quebradas em menores), duplas não produtivas, dentre outros. Porém, pela análise do que foi discutido, os testes de cada US aparentemente estão forçando as US a serem entregues no final da Sprint.
	
**Ação a ser tomada:** Sugerir um dojo de testes para a próxima sprint; quebrar mais ainda as US.

## Velocity
![](https://imgur.com/zzHGv5r.png)

[Clique aqui para acessar a imagem do Velocity](https://imgur.com/zzHGv5r.png)

**Análise:** O velocity da Sprint 2 aumentou em relação aos outros das Sprints passadas. Como a Sprint 0 teve um velocity muito baixo, os demais seguem prejudicados. Se considerar apenas as últimas duas Sprints, o velocity é mais estável e consegue indicar, provavelmente, o desempenho de produção do Time Scrum.

**Ação a ser tomada:** O velocity está, provavelmente, bem. Uma ação que poderia melhorar o indicador seria melhorar o conhecimento de testes, já que a Sprint 2 possui US que não foram entregues por testes.

## Quadro de presença nos Dailys
![](https://imgur.com/q53RYHe.png)

**Observações:** Domingo (15/10) não teve Daily. Sábado (21/10) é o dia em que é realizada a troca de Sprints.

**Análise:** Nem sempre é possível que todos os membros estejam presentes em todos os Dailys. Porém, na Sexta, apenas 3 membros estavam disponíveis para realizar o evento. Isso prejudicou um pouco sobre qual o estado atual da Sprint para alguns membros.
	
**Ação a ser tomada:** Evitar que dias como 20/10 (sexta) aconteçam novamente, ao melhor se comunicar em relação à imprevistos.

## Coleta de métricas
### Casos de testes
![](https://imgur.com/jiRhozU.png)

**Análise:** A ferramenta Codebeat indica que atualmente a cobertura de código do projeto é de 74%. Porém, 74% está abaixo da tolerância descrita no Plano de gerenciamento da qualidade para a Release 2.

**Ação a ser tomada:** É necessário corrigir os testes que estão mal feitos, por meio da criação de issues no GitHub do tipo “task”; implementar testes nas áreas que estão faltando e melhorar o conhecimento de testes do time.

### Issues
![](https://imgur.com/e7gFEsK.png)

**Análise:** A ferramenta, indicou um total de 6 issues no projeto inteiro. Isso é bom, indicando que o sistema desenvolvido possui uma boa manutenibilidade e provavelmente indicando que possui qualidade. O arquivo que possui maior proporção de issues é o indicado pela imagem acima. No caso, a proporção é de 0,14, o que indica que não está de acordo com o ideal definido, mas também está dentro da tolerância.

**Ação a ser tomada:** É necessário corrigir as partes que apresentam issues no sistema, criando issues do tipo “task” no GitHub e, tomando cuidado para não gerar mais issues em novas US.

### Complexidade
![](https://imgur.com/7igF8oC.png)

**Análise:** A ferramenta não está indicando arquivos com complexidade fora das tolerâncias no projeto. O arquivo com a maior complexidade do projeto é o indicado pela imagem acima, com 28 no índice. Como está abaixo da tolerância de 60, ele está provavelmente bom.

**Ação a ser tomada:** Manter o nível de qualidade de desenvolvimento ao verificar status nas ferramentas.

### Alinhamento de conhecimento
![](https://imgur.com/WIDjcLM.png)
![](https://imgur.com/dMeyWOP.png)

**Análise:** É possível perceber que existe uma falha nos conhecimentos de teste de ambas as equipes de MDS e GPP. Em relação às outras tecnologias, é possível melhorar o resultado para que atenda à tolerância definida, que é >= 4 para cada tecnologia. Porém, o foco atual deveria ser testes.

**Ação a ser tomada:** Sugerir um treinamento (Dojo) de testes para os times.

### Nível de motivação
![](https://imgur.com/sRmIwAg.png)

**Análise:** É possível ver que a equipe de MDS conseguiu atingir a tolerância ideal indicada para o projeto, >=4. Entretanto, GPP enfrentou dificuldades, com o índice igual a 3. Esse índice pode ser justificado para GPP pois vários dos membros tiveram que se dedicar a outras matérias, deixando um pouco de lado a matéria de GPP.

**Ação a ser tomada:** Sugerir evento para “descontrair”; reduzir a pontuação de US para a próxima Sprint.


## EVM

Nas tabelas abaixo estão os dados referentes ao gerenciamento de custos da sprint 1.

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint2-TabelaEVM.png">
	
[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint2-TabelaEVM.png)

De acordo com a tabela, o custo planejado e o real, que são equivalentes, é de R$ 3190,16 já o valor agregado corresponde a R$ 1595,08 pois apenas 50% dos pontos planejado foram entregues. Tal projeção é claramente refletida no grafico abaixo (Valor Planejado vs. Custo Real vs. Valor Agregado - Sprint 2).
Apesar de não ter completa do que foi planejado, é possivel perceber que houve uma estabilização nas entregas e que pode haver melhoria das entregas nas sprints seguintes.

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint2-ValorAgregado.png">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint2-ValorAgregado.png)

Na tabela abaixo temos o gráfico de Índice de Desempenho de Custo vs. Índice de Desempenho de Prazo onde o desempenho é de 0.5 que indica que em relação ao prazo o projeto está atrasado e o custo será mais alto que o planejado.


<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint2-Desempenho.png">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint2-Desempenho.png)


O gráfico abaixo, Variação de custo vs. Variação de prazo - Sprint 2, reforça o dado abstraído do gráfico anterior onde indica que em relação ao prazo o projeto está atrasado e o custo será mais alto que o planejado.

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint2-Variacao.png">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-AjudaConselheiro-Frontend/imgs/Sprint2-Variacao.png)



