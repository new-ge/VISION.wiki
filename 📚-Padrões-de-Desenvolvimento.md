Este documento descreve os **padrões de desenvolvimento** adotados pelo grupo **New Generation** para o projeto **Vision**, uma ferramenta de visualização de indicadores integrada ao sistema **Taiga**, voltada para a gestão de projetos. Os padrões aqui definidos têm como objetivo garantir a qualidade, consistência e organização do código, além de facilitar a colaboração entre os membros da equipe. Seguir essas diretrizes é essencial para o bom andamento do projeto e para que possamos garantir a excelência na entrega das soluções.

## 📚 Sumário

- [Estratégia de Branch](#estrategia-de-branch)
- [Padrões de Commit](#padrões-de-commit)
- [Code Review (Revisão de Código)](#code-review-revisão-de-código)
- [Definition of Done (DoD)](#definition-of-done-dod)
- [Definition of Ready (DoR)](#definition-of-ready-dor)
- [Ferramentas e Tecnologias](#ferramentas-e-tecnologias)


## Estratégia de Branch
<details>

### 🎯 Objetivo
Manter um padrão consistente para a criação de branches, facilitando a organização do repositório, rastreamento de tarefas e integração com a ferramenta Jira.

### 🧠 Integração com o Jira

As branches do projeto **Vision** são geradas automaticamente a partir das tarefas criadas no **Jira**. Esse processo segue um padrão definido, que facilita a vinculação entre código e atividades no board ágil.

### 🔁 Exemplo de branch gerada automaticamente

```bash
VSN-123
```
> O nome da branch corresponde diretamente ao identificador da tarefa no Jira.

---

## 🧱 Criação e Uso de Branches

- Cada desenvolvedor trabalha em sua própria branch, criada automaticamente ou manualmente com base na tarefa do Jira.
- As alterações devem ser **committed na própria branch de tarefa** (ex: `VSN-123`).
- Ao finalizar a tarefa, o desenvolvedor deve abrir um **Pull Request (PR)** da sua branch para a branch da sprint atual.

### 📌 Branch de destino dos PRs:

```bash
Sprint-[numero correspondente]
```
**Exemplo:**
```bash
Sprint-1
```

---

## 🔁 Fluxo de Pull Request

1. Verifique se sua branch está atualizada com a branch da sprint:

```bash
   git pull origin sprint-[número]
```

2. Crie o PR da sua branch (VSN-123) para a branch da sprint correspondente (sprint-25).

3. Preencha o título e a descrição da PR com clareza, referenciando a tarefa no Jira.

4. Aguarde a revisão e aprovação de pelo menos um membro da equipe antes de realizar o merge.


## ✅ Boas Práticas
- Faça commits pequenos, frequentes e com mensagens claras.

- Nunca faça merge direto na branch da sprint — utilize Pull Requests.

- Mantenha sua branch sincronizada com a branch da sprint para evitar conflitos.

- Referencie o ticket Jira na descrição da PR sempre que possível.

</details>

---
## Padrões de Commit

<details>

### 🎯 Objetivo
Padronizar as mensagens de commit para facilitar a leitura do histórico, rastreabilidade das tarefas e integração com ferramentas de versionamento e automação.

### 🧩 Convenção Utilizada

Adotamos o padrão de commits seguindo a convenção **_Conventional Commits_**, com a identificação e o número da branch, junto a descrição da tarefa.

### 🔁 Formato padrão

```bash
VSN-(nº da branch) - tipo: <mensagem em inglês que descreva a task>
```
## ✅ Exemplo
```bass
VSN-05 - feat: Implementation of access restriction functionality on the login screen
```
### 📌 Diretrizes para a Mensagem

- Escreva a **mensagem em inglês**.
- A mensagem deve ser **curta, objetiva** e descrever claramente o que foi feito.
- Siga o formato abaixo:

```bash
VSN-(nº da branch) - tipo: <mensagem>
```

### 🏷️ Tipos de commit aceitos

| Tipo       | Descrição                                                  |
|------------|-------------------------------------------------------------|
| `feat`     | Nova funcionalidade adicionada                             |
| `fix`      | Correção de bugs                                           |
| `docs`     | Atualizações na documentação                               |
| `style`    | Alterações de estilo (formatação, identação, etc.)         |
| `refactor` | Refatoração sem alterar funcionalidades                    |
| `test`     | Adição ou modificação de testes                            |
| `chore`    | Atualizações de build ou configurações auxiliares          |
| `ci`       | Alterações na configuração de integração contínua          |
| `misc`     | Outras alterações não cobertas pelas categorias acima      |

</details>

## Code Review (Revisão de Código)
<details>

### 🎯 Objetivo
Garantir a qualidade do código-fonte por meio de revisões colaborativas, garantindo que as entregas estejam alinhadas com os padrões técnicos, funcionais e de estilo definidos pelo time.

### ✅ Regras Gerais

- Todo código deve ser revisado antes do *merge*.
- Pull Requests devem conter **descrições claras e objetivas**.
- As revisões devem ser feitas com foco em **melhoria contínua**, não em apontamentos pessoais.
- Priorize **feedbacks construtivos** e, quando possível, sugira soluções.

### 🧾 Checklist para revisão

- [ ] O código está funcionando corretamente?
- [ ] Existem testes (automatizados ou manuais) cobrindo a funcionalidade?
- [ ] O código está seguindo os padrões definidos pelo time?
- [ ] A nomenclatura (variáveis, funções, arquivos) está clara e descritiva?
- [ ] Há trechos duplicados ou desnecessários?
- [ ] A documentação foi atualizada (README, Swagger, etc.)?
- [ ] O commit segue o padrão definido no projeto?
- [ ] O código é facilmente compreensível por outros devs?

### 📌 Boas práticas

- Evite *merges* diretos em branches principais (`main`, `dev`).
- Use comentários claros e respeitosos no código e nos PRs.
- Sempre que possível, aproveite o review para compartilhar boas práticas e aprendizados.

### 🧪 Exemplo de título de Pull Request

```bash
Merge pull request #19 from new-ge/VSN-98
```

#19: O número 19 é o identificador único do Pull Request.

VSN-98: A branch de origem, que neste caso é a VSN-98, corresponde à tarefa ou issue vinculada ao Jira.

</details>

## Definition of Done (DoD)
<details>

</details>

## Definition of Ready (DoR)
<details>

### 🎯 Objetivo
**Definition of Ready (DoR)** define os critérios que devem ser atendidos para considerar uma tarefa pronta para ser trabalhada. Abaixo estão os requisitos técnicos e as ferramentas a serem utilizadas para cada funcionalidade.

### 🟢 DoR por Requisito

## Requisitos por Funcionalidade

| Funcionalidade                           | **Spring Boot** | **PrimeVue PieChart** | **PrimeVue LineChart** | **PrimeVue BarChart** | **Day.js** | **Spring Security** | **PrimeVue DataTable** | **PrimeVue Badge** | **PrimeVue MultiSelect** | **PrimeVue Dropdown** | **PrimeVue Chart** |
|-------------------------------------------|-----------------|-----------------------|------------------------|-----------------------|------------|---------------------|------------------------|--------------------|------------------------|-----------------------|--------------------|
| **Cálculo de dados por etiqueta**         | ✅               | ✅                    |                        |                       |            |                     |                        |                    |                        |                       |                    |
| **Consulta por período**                  | ✅               |                       | ✅                     |                       | ✅         |                     |                        |                    |                        |                       |                    |
| **Cálculo por período**                   | ✅               |                       |                        | ✅                    | ✅         |                     |                        |                    |                        |                       |                    |
| **Cálculo por status**                    | ✅               | ✅                    |                        |                       |            |                     |                        |                    |                        |                       |                    |
| **Cálculo de tempo médio**                | ✅               |                       | ✅                     |                       | ✅         |                     |                        |                    |                        |                       |                    |
| **Consulta de retrabalho por operador**  | ✅               |                       |                        |                       |            |                     | ✅                     | ✅                 |                        |                       |                    |
| **Cálculo por status (novamente)**        | ✅               | ✅                    |                        |                       |            |                     |                        |                    |                        |                       |                    |
| **Cálculo de tempo médio (novamente)**    | ✅               |                       | ✅                     |                       | ✅         |                     |                        |                    |                        |                       |                    |
| **Consulta de dados por colaborador**     | ✅               |                       |                        |                       |            |                     | ✅                     |                    | ✅                     |                       |                    |
| **Cálculo de retrabalho**                 | ✅               |                       |                        | ✅                    |            |                     |                        |                    |                        |                       |                    |
| **Consulta específica por time**          | ✅               |                       |                        | ✅                    |            |                     |                        |                    | ✅                     |                       |                    |
| **Consulta de retrabalho por projeto**   | ✅               |                       |                        |                       |            |                     | ✅                     | ✅                 |                        |                       |                    |
| **Controle de acesso**                   | ✅               |                       |                        |                       |            | ✅                   | ✅                     |                    |                        |                       |                    |
| **Autenticação**                          | ✅               |                       |                        |                       |            | ✅                   |                        |                    |                        |                       |                    |
| **Lógica de negócio e controle de acesso**| ✅               |                       |                        |                       |            | ✅                   | ✅                     |                    | ✅                     |                       |                    |
| **Integração com sistemas externos**     | ✅               |                       |                        |                       |            |                     |                        |                    |                        |                       | ✅                 |
| **Cálculo e agregação de dados**          | ✅               | ✅                    |                        |                       |            |                     |                        |                    |                        |                       |                    |
| **Cálculo por período (novamente)**       | ✅               |                       | ✅                     |                       | ✅         |                     |                        |                    |                        |                       |                    |
| **Cálculo por período (finalmente)**      | ✅               |                       |                        | ✅                    | ✅         |                     |                        |                    |                        |                       |                    |



</details>

## Ferramentas e Tecnologias

<details>

## 1. Gestão do Projeto
<details>

### 🎯 Objetivo
A gestão do nosso projeto é uma parte fundamental para o sucesso do desenvolvimento e, para isso, utilizamos ferramentas de monitoramento e comunicação que nos ajudam a manter todos alinhados e organizados.

### 📊 Monitoramento de Tarefas
- **Ferramenta utilizada**: **Jira**.  
O Jira é nossa principal ferramenta de gerenciamento de tarefas, onde todas as atividades são registradas, monitoradas e atribuídas aos membros da equipe.

### 🔄 Metodologia Ágil
- **Metodologia utilizada**: **Scrum**.  
Adotamos o Scrum para garantir entregas rápidas e iterativas. O Scrum nos permite realizar sprints (ciclos curtos de trabalho), com revisões constantes e melhorias contínuas no processo.

### 📱 Comunicação da Equipe
- **Canais de comunicação**: **WhatsApp**, **Teams** e **Discord**.  
Esses canais são usados para discussões informais, troca de ideias rápidas e dúvidas. O WhatsApp é utilizado para mensagens rápidas, o Teams é onde realizamos as reuniões de status e discussões mais detalhadas, e o Discord fica disponível para chamadas de voz quando necessário.

### 💻 Reuniões
- **Plataforma utilizada**: **Teams (Fatec)**.  
As reuniões de alinhamento e discussões mais técnicas são realizadas pelo Microsoft Teams, garantindo que todos os membros possam se conectar facilmente, independentemente da sua localização.
</details>

## 2. Desenvolvimento Back-end

<details>

### 🎯 Objetivo
Para o desenvolvimento do **back-end** da ferramenta **Vision**, seguimos práticas modernas e eficientes, adotando tecnologias que garantem a performance, segurança e escalabilidade do sistema.

### 🖥️ Ferramentas e Tecnologias

- **IDE**: Utilizamos o **Visual Studio Code (VSCode)**, uma IDE leve e altamente extensível, adequada para o desenvolvimento em Java.
  
- **Linguagem de Programação**: A linguagem principal utilizada para o back-end é o **Java 21**, uma versão moderna e estável da linguagem, garantindo performance e segurança.

- **Framework**: O **Spring Boot** é utilizado para construir a aplicação de forma simples e rápida, aproveitando seus recursos como injeção de dependências, segurança e suporte a APIs RESTful.

- **Banco de Dados**: O sistema de gerenciamento de banco de dados utilizado é o **PostgreSQL**, conhecido por sua robustez e alta performance em grandes volumes de dados.

- **Container**: O **Docker** é utilizado para containerizar a aplicação, garantindo que o ambiente de desenvolvimento seja o mesmo em todas as máquinas e facilitando a integração contínua e a escalabilidade.

- **Controle de Versão**: O **GitHub** é a plataforma escolhida para o controle de versão do código-fonte, permitindo o gerenciamento de versões, branches e o trabalho colaborativo.

- **Documentação da API**: A documentação da API é gerada automaticamente utilizando o **Swagger**, garantindo que todos os endpoints da aplicação sejam bem documentados e acessíveis para os desenvolvedores.

- **Testes**: O **SonarSource Cloud** é utilizado para realizar a análise estática do código e garantir que estamos seguindo boas práticas de desenvolvimento, além de identificar vulnerabilidades e problemas de qualidade no código.
</details>

## 3. Desenvolvimento Front-end

<details>

### 🎯 Objetivo
O desenvolvimento do **front-end** da ferramenta **Vision** visa oferecer uma interface intuitiva e responsiva, com foco na experiência do usuário. Utilizamos tecnologias modernas que garantem a interatividade da plataforma e sua integração com o back-end.

### 🖥️ Ferramentas e Tecnologias

- **IDE**: Para o desenvolvimento front-end, também utilizamos o **Visual Studio Code (VSCode)**, que é leve, eficiente e amplamente utilizado pela comunidade de desenvolvedores JavaScript.
  
- **Linguagens de Programação**: As principais linguagens utilizadas são **JavaScript**, **CSS** e **HTML**, que são essenciais para a construção das interfaces e interatividade da aplicação.

- **Frameworks**: Utilizamos o **Vue.js**, um framework progressivo de JavaScript para a criação de interfaces dinâmicas e reativas, além do **PrimeVue**, que nos fornece componentes prontos e responsivos para uma melhor experiência do usuário.

- **Container**: Também utilizamos o **Docker** para garantir que o ambiente de desenvolvimento front-end seja configurado de forma consistente em todas as máquinas.

- **Controle de Versão**: O **GitHub** é utilizado para o controle de versão do código-fonte, garantindo que a equipe consiga gerenciar as alterações de forma eficiente.

- **Design e Protótipos**: Utilizamos o **Figma** como ferramenta principal de design para criar protótipos de alta fidelidade e garantir que a interface atenda às necessidades do usuário.

- **Gráficos**: Para a visualização de dados e indicadores, usamos o **Chart.js**, uma biblioteca JavaScript robusta para gráficos interativos e personalizados.

</details>

</details>
