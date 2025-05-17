# ♾️ DevOps

DevOps é uma prática que combina desenvolvimento de software (Dev) e operações de TI (Ops) para melhorar a colaboração e a eficiência entre essas duas áreas.
O objetivo do DevOps é acelerar o ciclo de vida do desenvolvimento de software, desde a criação até a entrega, por meio de automação, integração contínua, entrega contínua e colaboração constante.
A ideia central do DevOps é permitir que as equipes de desenvolvimento e operações trabalhem juntas de forma mais ágil, sem barreiras entre elas, para entregar software de alta qualidade de maneira mais rápida e eficiente. Ele também enfatiza o uso de ferramentas e processos automatizados para facilitar testes, deploys e monitoramento.
Em resumo, DevOps busca quebrar silos organizacionais e criar uma cultura de colaboração que permita o lançamento contínuo e mais confiável de aplicações.

DevOps é composto por Requirement Tracking (DevOps) no Projeto, Testes Unitários, Deploy Automático, Quality Assurance, Database Management, CI e Monitoramento.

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

</details>

# 💯 Quality Assurance (DevOps)

<details>

---

## ✅ O que é o Quality Assurance?

QA (Quality Assurance) é a área de DevOps responsável por garantir a qualidade do projeto — como o próprio nome diz.

🔍 Isso inclui:
- Prevenir bugs  
- Validar requisitos  
- Automatizar testes  
- Analisar riscos  
- Garantir que o produto final esteja funcionando corretamente antes de chegar ao usuário  

🧠 O papel do QA vai além de testar: ele **ajuda a garantir que o processo de desenvolvimento entregue valor com qualidade.**

---

## 🎯 Qual a diferença do Quality Assurance para o Scrum Master?

A diferença está no foco de cada papel:

- **QA:** garante a **qualidade técnica e funcional** do software  
- **Scrum Master:** garante uma **entrega ágil e de melhoria contínua**

---

## 🛠️ Como é Implementado no Nosso Projeto?

**1. 🔎 Revisão de Requisitos**  
> Verificamos se os requisitos da API estão claros, testáveis e completos.

**2. 🧪 Testes Manuais**  
> Realizamos testes nos endpoints (GET, POST, PUT, DELETE) com ferramentas como **Postman** para validar as respostas esperadas.

**3. 🤖 Testes Automatizados**  
> Utilizamos frameworks como **JUnit (Java)** para garantir que as funcionalidades sigam funcionando mesmo após mudanças no código.

**4. 🧼 Integração com SonarQube**  
> A análise estática é feita para identificar problemas de segurança, bugs e manutenibilidade.

**5. 🧬 Validação com Dados Reais e Simulados**  
> Testamos com cenários reais e dados inválidos para validar comportamento e tratamento de erros. *(end2end, alertas...)*

---

## 🔄 Fluxo de Trabalho do QA

**📌 Planejamento**  
> QA participa da definição dos critérios de aceite das funcionalidades.

**🧑‍💻 Desenvolvimento**  
> O Dev implementa e o QA acompanha, revisa e levanta pontos de melhoria.

**📋 Criação de Casos de Teste**  
> O QA cria testes para cobrir os cenários principais e alternativos.

**▶️ Execução de Testes**  
> Testes manuais e/ou automatizados são executados.

**🐞 Relato de Bugs**  
> Caso um erro seja encontrado, ele é reportado para correção.

**✅ Revalidação**  
> Após correção, o QA testa novamente para garantir que o problema foi resolvido.

**🚀 Validação Final**  
> QA dá o "ok" para o deploy após todos os testes passarem.

---

## 🧰 Ferramentas Utilizadas

- **🧪 Postman** — Testar endpoints da API manualmente  
- **📘 JUnit** — Testes automatizados das funcionalidades  
- **🧠 SonarQube** — Análise estática de código (bugs, duplicações, segurança, etc)  
- **🔁 Git/GitHub** — Controle de versões e rastreio de bugs por meio de Issues/PRs  

---

## 🧾 Exemplo de Processo de QA

**Feature:** *Novo endpoint de cadastro de usuário*

1. QA revisa o requisito:  
> o que o endpoint deve fazer, quais campos são obrigatórios, etc.

2. QA testa via Postman o endpoint com:  
> ✔️ Dados válidos (espera-se sucesso)  
> ❌ Dados inválidos (espera-se erro claro)

3. QA valida as mensagens de erro e status HTTP retornados:  
> (ex: `400`, `201`, `500`)

4. QA executa os testes automatizados  
> (ou sugere criação se não existirem)

5. QA registra feedback em caso de inconsistência

6. Após ajustes, QA aprova a entrega da feature

---

## 🧩 Resumo

- QA é a área que **garante a qualidade do software**.  
- No projeto, QA atua **desde o planejamento até os testes finais da API**.  
- Utilizamos **Postman, SonarQube, JUnit**, entre outras ferramentas.  
- O QA trabalha junto com **Dev e DevOps** para garantir que o sistema funcione corretamente e com segurança antes de ser entregue ao usuário final.

</details> 

# Deploy Automático (DevOps)

<details>
 
### 1. O que é o Deploy Automático em DevOps e como funciona?

Deploy automático é uma prática essencial em DevOps que consiste em disponibilizar automaticamente novas versões de um software em ambientes como desenvolvimento, homologação ou produção, sem necessidade de intervenção manual. Isso é possível graças a pipelines de automação que testam, validam e publicam o código continuamente.
Essa abordagem garante que o software esteja sempre pronto para ser entregue, reduzindo significativamente conflitos entre funcionalidades e a ocorrência de bugs. Além disso, promove integração contínua entre os times e aumenta a confiabilidade e a velocidade das entregas.

### 2. Como é Implementado no Nosso Projeto?

Atualmente, ao final de cada sprint, realizamos a marcação de uma Tag no GitHub (um ponto específico e importante na linha do tempo do projeto), seguida da criação de uma Release, que representa a publicação formal daquela versão do software.
Com a adoção de uma nova ferramenta integrada ao GitHub Actions, passaremos a automatizar esse processo. Essa integração permitirá a distribuição automática dos arquivos para os ambientes de Desenvolvimento e Produção, mantendo o projeto sempre atualizado e disponível enquanto estiver ativo. Esse fluxo torna o processo mais ágil, seguro e escalável.

#### Mudanças nas Sprints
Sprint-1 - Fizemos manualmente todo deploy feito e disponibilizado para o público, feito a partir de uma release, sob nossa responsabilidade de versionar e consertar os conflitos que viriam de acordo com cada Pull Request.

Sprint-2 - Fizemos manualmente todo deploy feito e disponibilizado para o público, feito a partir de uma release, sob nossa responsabilidade de versionar e consertar os conflitos que viriam de acordo com cada Pull Request.

Sprint-3 - Implementaremos o Octopus Deploy para conseguirmos um controle melhor de todas as versões e ter um histórico mais fácil de cada versão que existiu e cada mudança que foi feita no projeto. Além de um sistema que automatizadamente passa pelo CI e aplica a mudança na branch correspondente.

### 3. Ferramentas Utilizadas
- Octopus Deploy;
- Github Actions (em conjunto com o CI);

</details>

# Testes Unitários
<details>

## Visão Geral
Será adotada uma padronização para a implementação de testes unitários, com foco na validação segura e isolada da lógica de negócio das classes de Service, 
seguindo práticas de TDD/BDD. No back-end, serão utilizados JUnit e Mockito; no front-end, o Vitest. 
O SonarQube será empregado para garantir a qualidade do código. 
Todos os métodos relevantes deverão ter cobertura adequada de testes.

# Implementação

## Frontend
No Vue.js, o Vitest é usado para testar componentes, funções e lógica de forma isolada, garantindo que cada parte do seu código funcione corretamente. 
O Vitest é uma ferramenta de testes moderna que funciona perfeitamente com projetos que usam Vite e Vue.js. Ele permite criar testes unitários de forma rápida, simples e com excelente desempenho.
Para realizar a implementação é necessária a instalação atráves do Node Package Manager (NPM).

``` npm
npm install -D vitest
```

### Demonstração do package.json


``` json
{
  "scripts": {
    "test": "vitest"
  }
}
```

### Execução dos testes

Para executar os testes de maneira local no Vue.js é necessário utilizar o comando de execução do NPM

`npm run test`



### Estruturação dos testes
No código abaixo se encontra como deve estar estruturado o teste exatamente, lembrando que caso venha a ocorrer algum problema com o teste durante o desenvolviemnto, como caso o mesmo deixe de funcionar, é de responsabilidade do próprio Dev solucioná-lo antes de dar continuidade ao desenvolvimento de outras tasks.

por padrão o nome do teste deve ser em inglês, se atentando sempre a coerencia e a descrição sucinta porém entendivel do que deve ocorrer neste teste.

``` javascript
import { assert, test } from 'vitest'
import {method} from '../java/method' //importação do método a ser testado

test("test that tests and gets results", () => {
    //Arrange: Definir as variaveis e/ou mocks
    //Act: executar os métodos
    //Asserts: verfificar os resutados obtidos com os esperados.
}
```
Para a criação de um novo teste navegue até a pasta de testes no Frontend do projeto, e lá crie o teste para o arquivo desejado, dentro do teste não esqueça de importar o método desejado conforme demonstra o código acima. 

### Boas práticas e regras para os testes
* Cada teste deve cobrir um comportamento ou cenário específico.
* Manter sempre o padrão Arrange, Act, Asserts (AAA)
* Mockar dependências externas



## Backend
Para o backend basta utilizar o pacote de dependências spring-boot-starter-test, o mesmo ja reúne todas as ferramentas e bibliotecas necessárias com por exemplo Mockito, Junit e Assertj para escrevere executar testes automatizados em aplicações Java, assim simplificando a criação e configuração de testes.
Para realizar a instalação basta adicionar a dependência ao Arquivo POM.xml

### Demonstração no POM.xml
``` xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-test</artifactId>
  <scope>test</scope>
</dependency>
```
### Execução dos testes

Para Executar os testes é necessário rodar o comando de testes do maven que está sendo utilizado como gerenciador de dependências, ferramentas e bibliotecas dentro do projeto Vision.


`mvn test`

### Estruturação de testes
No código abaixo se encontra como deve estar estruturado o teste exatamente, lembrando que caso venha a ocorrer algum problema com o teste durante o desenvolviemnto, como caso o mesmo deixe de funcionar, é de responsabilidade do próprio Dev solucioná-lo antes de dar continuidade ao desenvolvimento de outras tasks.

Por padrão o nome do teste deve ser em inglês, se atentando sempre a coerencia e a descrição sucinta porém entendivel do que deve ocorrer neste teste.

```java
@Test
@DisplayName("test that tests and gets results")
void test() {
    //Arrange: Definir as variaveis e/ou mocks
    //Act: executar os métodos
    //Asserts: verfificar os resutados obtidos com os esperados.
}
```
Para a criação de um novo teste vá até a pasta de testes no backend do projeto spring-boot, e lá crie um novo arquivo de testes para a classe escolhida

### Boas práticas e regras para os testes 
* Teste apenas uma responsabilidade por método
* Cubra cenários positivos e negativos
* Utilização corretas dos mocks
* Use assertAll para validar múltiplas condições no mesmo teste
* Código Limpo e organizado
</details>