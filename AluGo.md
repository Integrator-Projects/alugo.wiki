## Visão Geral
A gestão de propriedades no ramo imobiliário se depara com desafios como processos ineficazes, questões comumente ligadas a técnicas manuais ou instrumentos ultrapassados. Para lidar com esses obstáculos, foi criado um sistema que combina funções em uma plataforma unificada, garantindo maior rapidez nas operações. A solução possibilita a administração de propriedades e contratos de maneira organizada, como também facilitar o gerenciamento de fila de espera de novos inquilinos.

## Objetivos
O objetivo do projeto é criar uma plataforma online que simplifique a administração de propriedades, contratos e inquilinos, diminuindo a necessidade de trabalho manual e falhas administrativas. O sistema unifica procedimentos em um único local, proporciona ferramentas intuitivas para registro de informações, gerencia lista de espera para locatários e oferece uma solução web acessível para donos de imóveis.

## Diagrama de Caso de Uso

![image](https://github.com/user-attachments/assets/c6657dc6-aa21-47f7-a116-eb5628e0eedc)

## Arquitetura do Sistema

![arquitetura-alugo drawio](https://github.com/user-attachments/assets/63e685b5-0ee8-4db0-aac5-5c767c6cc91d)


## Modelo Lógico

![image](https://github.com/user-attachments/assets/968ca660-2629-48aa-84b4-7f7fdfa2c5a0)


## Tecnologias Utilizadas
- Spring Boot 

Spring Boot é um framework Java que proporciona escalabilidade e segurança.

- Django (Microsserviço)

Framework produtivo e familiar aos membros da equipe.

- RabbitMQ

Broker de mensageria Open Source utilizado para comunicação assíncrona com o Microsserviço em Django e envio de emails de convite de usuários.

- Keycloak

Serviço robusto de autenticação, autorização e gerenciamento de usuários. Permite usar técnicas como SSO e outros recursos já prontos e implementados.

- Docker

Ferramenta de virtualização de serviços (containers) que permite executar a aplicação em um ambiente isolado e facilita o deploy.

- Grafana

Ferramenta de monitoramento de operações para o banco de dados. 

- AWS (EC2)

Serviço em nuvem para executar a aplicação e fornecer acesso aos usuários. 

- Mini io

Bucket para armazenar arquivos estáticos. No caso do AluGO, será utilizado para armazenar os arquivos de contrato que o usuário enviar.

- Next.js

Framework front end robusto para desenvolvimento de aplicações performáticas, dinâmicas e escaláveis.

- Junit, Mockito, Cypress

Ferramentas de testes que permitem aumentar a qualidade do sistema desenvolvido

## Estratégia de implementação do Microsserviço

O sistema irá possuir um microsserviço implementado em Django que será responsável pelo processamento de arquivos. O sistema poderá receber contratos preenchidos manualmente ou digitados. O microsserviço deverá ser capaz de ler o contrato, extraindo informações do inquilino e enviar como resposta um json com os dados do inquilino que será cadastrado no sistema principal. Por ser uma operação assíncrona, será utilizado o RabbitMQ para comunicação entre a aplicação principal e o microsserviço.  

## Planejamento do Projeto

1. Divisão de responsabilidades da equipe

A equipe foi organizada para otimizar as tarefas e garantir o progresso eficiente do projeto:

- **Documentação e Planejamento Acadêmico**: Uma integrante foi responsável por toda a documentação do sistema, incluindo a elaboração de casos de testes, relatórios e tabelas. Como também por atender às exigências acadêmicas relacionadas à criação de documentação de testes de software, gestão do ciclo de vida do projeto e análise dos sistemas corporativos envolvidos.
- **Desenvolvimento Back-end**: A segunda integrante ficou responsável pela implementação do sistema, atuando diretamente na parte backend do projeto. Ela garantiu a construção da lógica e das funcionalidades, implementando a arquitetura necessária para o correto funcionamento do sistema.
- **Colaboração**: Todas as integrantes participaram de reuniões periódicas para alinhamento das atividades, discussão de ajustes necessários e implementação de soluções. A ideia inicial do sistema foi formulada pela desenvolvedora backend, refletindo a colaboração ativa entre as partes envolvidas desde o início do projeto.

2. Metodologia de trabalho

A equipe seguiu uma abordagem colaborativa, com uma clara divisão de responsabilidades e reuniões para promover alinhamento do sistema. Cada integrante focou em sua área específica, mas todas participaram das decisões do projeto, garantindo que a teoria e a prática estivessem integradas. Essa metodologia de trabalho promoveu a eficiência na execução e no desenvolvimento das soluções propostas

Durante o desenvolvimento, foi utilizado a metodologia kanban para gerenciamento das atividades e o Git Flow para versionamento de código.