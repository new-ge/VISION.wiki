
# Requirement Tracking (DevOps) no Projeto

<details>

## 📑 Sumário

1. [O que é Requirement Tracking?](#o-que-é-requirement-tracking)
2. [Como é Implementado no Nosso Projeto?](#como-é-implementado-no-nosso-projeto)
    1. [Definição e Registro de Requisitos](#definição-e-registro-de-requisitos)
    2. [Rastreamento de Requisitos no Jira](#rastreamento-de-requisitos-no-jira)
    3. [Integração com GitHub e CI/CD](#integração-com-github-e-cicd)
    4. [Automatização de Feedback](#automatização-de-feedback)
    5. [Monitoramento Contínuo](#monitoramento-contínuo)
    6. [Relatórios e Dashboards no Jira](#relatórios-e-dashboards-no-jira)
3. [Fluxo de Trabalho de Requirement Tracking](#fluxo-de-trabalho-de-requirement-tracking)
4. [Ferramentas Utilizadas](#ferramentas-utilizadas)
5. [Exemplo de Processo de Requirement Tracking](#exemplo-de-processo-de-requirement-tracking)
6. [Resumo](#resumo)


📋 Requirement Tracking (DevOps)
O que é Requirement Tracking?
Requirement Tracking é o processo de gerenciar, rastrear e garantir que todos os requisitos do projeto sejam atendidos durante o ciclo de vida do desenvolvimento. Ele envolve o uso de ferramentas e práticas que permitem que a equipe de desenvolvimento e operações acompanhe os requisitos de forma eficiente, desde a sua definição até a entrega final. No contexto de DevOps, isso significa integrar o acompanhamento de requisitos com os processos de integração contínua (CI), entrega contínua (CD) e monitoramento contínuo.

No nosso projeto, estamos utilizando Jira para gerenciar o rastreamento de requisitos, integrando-o com nosso pipeline de CI/CD e utilizando GitHub Actions para garantir que os requisitos sejam atendidos ao longo de todas as etapas do desenvolvimento.

Como o Requirement Tracking é Implementado no Nosso Projeto?
No nosso projeto, o Requirement Tracking é implementado de forma eficiente, garantindo que todos os requisitos definidos no início do projeto sejam cumpridos e rastreados durante o ciclo de vida do software.

1. Definição e Registro de Requisitos
No início do projeto, todos os requisitos são definidos e registrados no Jira como issues (tarefas) ou user stories.

Cada requisito ou user story é associado a um epic para agrupá-los em temas maiores, ajudando a organizar as tarefas de forma clara.

Os requisitos são descritos detalhadamente, incluindo critérios de aceitação que definem como o requisito será considerado atendido.

2. Rastreamento de Requisitos no Jira
O Jira é usado para rastrear todos os requisitos e associá-los a sprints, epics e histórias de usuário.

Cada requisito é priorizado com base nas necessidades do cliente e nos objetivos do projeto.

A equipe de desenvolvimento pode visualizar o progresso de cada requisito, desde o início (análise) até a entrega final (deploy).

3. Integração com GitHub e CI/CD
Durante o desenvolvimento, as pull requests (PRs) e commits no GitHub são associados diretamente a issues do Jira, permitindo rastrear qual código está atendendo a qual requisito.

GitHub Actions é usado para automação de CI/CD, o que permite que cada requisito seja testado automaticamente e validado em cada etapa do pipeline (build, teste, deploy).

Quando um requisito é implementado, o código é enviado para o repositório GitHub, e o status da issue do Jira é atualizado automaticamente, indicando que o requisito foi atendido ou que a implementação está em andamento.

4. Automatização de Feedback
O feedback sobre os requisitos é automatizado através do Jira Automation e GitHub Actions.

Se uma build falhar ou se um requisito não for atendido corretamente, o status do Jira é atualizado para refletir o problema, e notificações são enviadas à equipe.

Após a validação bem-sucedida no pipeline, o status do requisito no Jira é alterado para Concluído ou Aceito.

5. Monitoramento Contínuo
O monitoramento contínuo é parte essencial do DevOps, e isso também se aplica ao Requirement Tracking. Usamos ferramentas de monitoramento (como Prometheus, Grafana, etc.) para garantir que os requisitos estejam funcionando corretamente em ambiente de produção.

Qualquer falha ou mudança nas condições do sistema que afete os requisitos pode ser detectada rapidamente e tratada, garantindo que a entrega do software atenda aos requisitos acordados.

6. Relatórios e Dashboards no Jira
Utilizamos dashboards personalizados no Jira para visualizar o progresso do atendimento aos requisitos. Esses dashboards mostram:

Quantos requisitos foram implementados.

Quantos estão em progresso.

Quantos foram concluídos com sucesso.

Tempo de execução de cada requisito.

Isso ajuda a manter todos os membros da equipe alinhados quanto ao progresso e à priorização das tarefas.

Fluxo de Trabalho de Requirement Tracking
Definição de Requisitos: Os requisitos são definidos e registrados no Jira como user stories.

Desenvolvimento e Implementação: Os requisitos são rastreados à medida que as tarefas são implementadas e os commits são feitos no GitHub.

Testes Automatizados: Durante o processo de CI/CD, os requisitos são testados automaticamente usando GitHub Actions.

Entrega e Monitoramento: Após o deploy, o sistema é monitorado para garantir que os requisitos estão funcionando conforme esperado.

Fechamento de Requisito: Após a validação de que o requisito foi atendido, a issue no Jira é marcada como concluída.

Ferramentas Utilizadas
Jira: Para o rastreamento de requisitos e gerenciamento de tarefas.

GitHub: Para versionamento de código e integração com o Jira.

GitHub Actions: Para automação de CI/CD e feedback contínuo sobre a implementação dos requisitos.

Jira Automation: Para automatizar o processo de transição de status e notificações.

Prometheus / Grafana: Para monitoramento contínuo da implementação e funcionamento dos requisitos.

Exemplo de Processo de Requirement Tracking
Criação de Requisito: Um requisito é criado no Jira com a descrição completa, critérios de aceitação e as histórias de usuário associadas.

Desenvolvimento: A equipe de desenvolvimento implementa o requisito no código, e os commits são associados à issue do Jira.

Build e Testes: O GitHub Actions executa a pipeline de CI/CD, testando automaticamente o requisito implementado.

Feedback e Correções: Se um requisito falha nos testes ou durante o deploy, o Jira é atualizado automaticamente e a equipe é notificada para corrigir o problema.

Validação e Conclusão: Quando o requisito é validado com sucesso no ambiente de produção, a issue no Jira é marcada como Concluída.

Resumo
O Requirement Tracking (DevOps) no nosso projeto envolve o uso do Jira para gerenciar e rastrear os requisitos ao longo de todas as fases do ciclo de vida do desenvolvimento. Integrado com GitHub e GitHub Actions, o processo permite automação no rastreamento de requisitos, garantindo que todos os requisitos sejam atendidos, testados e monitorados de forma contínua, proporcionando feedback em tempo real e controlando o progresso do projeto de forma eficaz.

Se você tiver qualquer dúvida ou quiser mais detalhes sobre o Requirement Tracking no nosso projeto, sinta-se à vontade para entrar em contato!

</details>

# 🧊 Database Management (DevOps) 

<details>


## 📑 Sumário

1. 📋 [Como funciona o Database Management (Banco de Dados) em DevOps?](#como-funciona-o-Database-Management-(Banco-de-Dados)-em-DevOps)
2. ⚙️ [Como é Implementado no Nosso Projeto?](#como-é-implementado-no-nosso-projeto)
3. 🛠️ [Ferramentas Utilizadas](#ferramentas-utilizadas)
4. 🧱 [Estrutura de Versionamento]()
5. 🚧 [XXXDescrever](#XXXDescrever)



## 📋 Como funciona o Database Management (Banco de Dados) em DevOps?
Se trata da aplicação de um conjunto de práticas, ferramentas e processos que integram o gerenciamento de banco de dados ao fluxo do DevOps. 
Se resumo em:
* Controle de versão de esquemas e scripts SQL;
* Automatização de criação, alteração e versionamento do banco;
* Testes automatizados com base em dados e scripts;
* Migrações seguras e consistentes em todos os ambientes (dev, QA, prod)


## ⚙️ Como é implementado no nosso projeto?

### Objetivo no projeto




### Principais alterações

* Sprint 1: iniciamos com MySQL mas devido a incompatibilidade com o SonarQube, houve a necessidade de alterar e considerar o PostgreeSQL para o desenvolvimento do projeto.


* Sprint 2: Sem alterações significativas, apenas inclusões no Script (definido anteriormente na Sprint 1);

* Sprint 3: Alteração de senha para manter a segurança do nosso Banco de Dados.


### Desafios e Soluções




## 🛠️Ferramentas Utilizadas

- Linguagens: Java, SQL
- Bibliotecas: datetime, json
- Banco de Dados: PostegreSQL
- API:API REST TAIGA
- Dashboard: React
- DevOps: Jira + GitHub, Docker, CI/CD


## 🧱 Estrutura de Versionamento

### Versão 1 

- Diagrama Estrela
- Script SQL
- [Back-End](https://github.com/new-ge/API_5SEM_BACK-END/releases/tag/release-1)
- [Front-End](https://github.com/new-ge/API_5SEM_FRONT-END/releases/tag/Release-1)



### Versão 2 

- Diagrama Estrela
- Script SQL
- [Back-End](https://github.com/new-ge/API_5SEM_BACK-END/releases/tag/release-2)
- [Front-End](https://github.com/new-ge/API_5SEM_FRONT-END/releases/tag/Release-2)

### Versão 3 


Os scripts de migração estão localizados em:



## 🚧 XXXDescrever

