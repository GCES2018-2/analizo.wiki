# Planejamento

## Metodologia de Desenvolvimento
Foi definido inicialmente entre o time que o modelo de desenvolvimento seria através de pareamento de duplas. Isso porém, até que fosse necessário. Isso quer dizer que quando o time se sentir engajado o suficiente, poderá trabalhar individualmente. 

## Política de Branches e Pull Requests
### Branches
Ao se resolver uma issue será adotado o seguinte padrão de nomenclatura de branch:
 _issue-XX-nome-da-issue_
### PRs Internos
Adotou-se a prática de pull-requests, isso quer dizer que se manterá a _branch_ master estável e alinhada, de modo que as _branches_ de trabalho irão ser criadas a partir da mesma e posteriormente irão gerar pull requests. Os pull requests por sua vez serão revisados pela outra dupla.
### PRs Externos
Ao se completar uma feature, serão geradas releases que por sua vez serão submetidas ao repositório oficial do Analizo.

## Requisitos Iniciais

Foram identificados junto ao cliente algumas frentes principais para trabalho:
* Automação do deploy Doxyparse 
* Automação do deploy Analizo
* Melhorar a portabilidade da ferramenta

Resolveu-se utilizar o quadro kanban do GitHub, centralizado no repositório do Analizo, para melhor acompanhamento e monitoramento do projeto. Para a próxima sprint foi sugerido pelo cliente iniciar com a automação do doxyparse. Para tal foi acordado que o time deverá quebrar essa feature em partes menores, utilizando do quadro kanban.

