# Análise do "Sistema de Gestão de Tarefas e Projetos"

A análise é uma etapa crucial no desenvolvimento do "Sistema de Gestão de Tarefas e Projetos". Durante essa fase, o escopo e os requisitos do projeto são claramente definidos para garantir que todas as necessidades sejam atendidas. Aqui estão alguns dos principais artefatos e resultados que podem ser derivados durante a análise:

## Lista de Requisitos

Este é um documento que enumera todos os requisitos do sistema. Para que o projeto seja considerado concluído, todos esses requisitos devem ser atendidos. No contexto do nosso sistema, alguns requisitos poderiam incluir:
- Gestão Holística das tarefas, projetos e metas.
- Interface amigável e intuitiva para navegação.
- Estrutura Hierárquica nas tarefas e projetos, com sub-tarefas e sub-projetos.
- Colaboração Eficiente, permitindo atribuir outros usuários a tarefas e projetos.

## Diagrama de Casos de Uso

Este diagrama representa as interações do usuário com o sistema. Ele descreve as ações que o usuário pode realizar e como o sistema responde. Por exemplo, um caso de uso para nosso sistema poderia ser: "O usuário busca todas as tarefas do dia".

## Protótipo de Tela

Uma representação visual da interface do usuário. Ele fornece uma visão de como as diferentes telas do sistema serão organizadas e quais elementos serão exibidos. 

## Diagrama de Classes

O Diagrama de Classes é uma representação visual das classes em um sistema e suas relações. Ele é uma ferramenta essencial em OOP (Programação Orientada a Objetos) para visualizar a estrutura do sistema. A descrição a seguir pode ser usada como base para criar o diagrama usando uma ferramenta de modelagem UML:

- **Classe usuário**: 
  - Propriedades: Nome (string), e-mail (string) e senha (string). 
  - Métodos: .
- **Classe Terefa**: 
  - Propriedades: titulo (string), descrição (string), due-date (date time), tarefa_pai (int), tarefas_filhas (lista int), projeto_pai (int), metas (lista int), responsáveis (lista int). 
  - Métodos: BuscarTarefasFilhas(), TransformarEmProjeto().
- **Classe Projeto**: 
  - Propriedades: titulo (string), descrição (string), due-date (date time), projeto_pai (int), projetos_filhos (lista int), tarefas_filhas (lista int), metas (lista int), colaboradores (lista int). 
  - Métodos: BuscarProjetosFilhos(), BuscarTarefasFilhas(), TransformarEmTarefa().

... [e assim por diante para as outras classes e suas propriedades/métodos]
![image](https://github.com/LucianoBWille/Life-Tasks-Manager/assets/52546153/75b83316-9721-46f3-8bab-fb39342aa32c)

## Diagrama de Atividades

Este diagrama é semelhante a um fluxograma e é usado para representar o fluxo de atividades ou operações em um sistema. Ele pode mostrar a sequência de atividades, decisões, início e fim de um processo, e como as atividades se inter-relacionam. É útil para representar o fluxo de trabalho do usuário ao usar o sistema ade gestão de tarefas.

## Diagrama de Sequência

Este diagrama mostra a interação entre objetos em uma sequência temporal. Ele representa como os objetos se comunicam e em que ordem. É útil para visualizar o fluxo de mensagens e a ordem das operações ao concluir uma tarefa, por exemplo.

## Diagrama de Comunicação

Este diagrama também mostra a interação entre objetos, mas se concentra mais nas relações e links entre os objetos do que na sequência temporal das mensagens.

## Diagrama de Estados

Representa os estados de um objeto e as transições entre esses estados. É útil para modelar o ciclo de vida de um pedido no cardápio digital.

## Diagrama de Componentes

Mostra a organização e as dependências entre componentes em um sistema. Pode ser usado para representar o fluxo de dados entre componentes, especialmente em sistemas orientados a serviços ou arquiteturas baseadas em micro serviços.
