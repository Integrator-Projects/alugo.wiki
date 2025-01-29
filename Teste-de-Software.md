### Plano de Teste

https://docs.google.com/spreadsheets/d/1LxXQaqdLtcF_ZK83kjNYfeyhUwulsl9KGHsg9y9d1Gg/edit?gid=1347703780#gid=1347703780

1. Ferramentas a serem utilizadas.
- **JUnit**: Ferramenta para a criação e execução de testes unitários.
- **Mockito**: Ferramenta para simulação de dependências (mocks) em testes.
- **Coverage**: Ferramenta para análise de cobertura de código.

2. Tipos de teste aplicados (unitário, integração, etc.).

### **Testes Unitários**

Avaliam o funcionamento correto de cada função ou método em separado (CRUD para tabelas individuais como Casa, Prédio, Apartamento, Funcionário, etc.). Nesta fase serão testadas as camadas de serviço e classes que possuem validação, como domínio.

3. Casos de teste;  
    - Criação de casos de teste unitário para as funcionalidades implementadas.
    
    https://docs.google.com/spreadsheets/d/1LxXQaqdLtcF_ZK83kjNYfeyhUwulsl9KGHsg9y9d1Gg/edit?gid=0#gid=0
    
    - Evidências de execução dos testes, como relatórios de ferramentas (ex.: cobertura de testes com Pytest, Jest, etc.).
    - Processo de seleção dos dados de teste:
    
    Na etapa inicial do projeto, as técnicas de teste funcional e estrutural orientaram a escolha dos dados de teste. As técnicas de análise de valor limite e classe de equivalência foram empregadas nos testes funcionais para identificar os casos de teste mais representativos para validar as funcionalidades implementadas. No teste estrutural, utilizou-se a ferramenta coverage para monitorar a cobertura do código, garantindo que todos os trajetos cruciais fossem verificados.
    
    - Critérios foram utilizados para cada técnica de teste:
    
    **Teste funcional:**
    
    Garantir que cada funcionalidade fosse testada de forma isolada, sem dependências externas, para facilitar a identificação de falhas.
    
    Verificar o cumprimento das regras de negócio e o correto tratamento de erros, assegurando que o sistema se comportasse conforme o esperado.
    
    **Teste estrutural:**
    
    Garantir uma cobertura de código que abrangesse os principais cenários e fluxos do sistema.
    
    Identificar e validar os caminhos críticos no código, buscando minimizar a possibilidade de bugs não detectados.
    

### Relatório de Resultados Parciais

1. Resultados obtidos nos testes realizados (taxa de sucesso/falha).

![image](https://github.com/user-attachments/assets/ee37b1f4-affd-474d-9432-e5ab42922742)

![image](https://github.com/user-attachments/assets/20b60b5d-6c79-4d43-b287-b3cf54e91986)

![image](https://github.com/user-attachments/assets/006bc9b9-f724-4787-8203-ca7ae38a3648)


2. Lições aprendidas na etapa inicial.

É crucial a fase de testes de software para garantir a qualidade e o funcionamento do sistema. 