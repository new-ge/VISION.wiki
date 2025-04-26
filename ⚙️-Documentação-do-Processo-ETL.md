
O processo ETL deste projeto tem como finalidade extrair dados da API da plataforma Taiga, realizar transformações necessárias para análise e armazená-los em um banco de dados analítico. Esses dados serão utilizados por uma aplicação web com dashboard e por uma API que fornece indicadores para usuários com diferentes níveis de acesso (Operador, Gestor, Admin).

## 📋 Sumário

1. [Objetivo do ETL](#objetivo-do-etl)
2. [Fontes de Dados (Extract)](#fontes-de-dados-extract)
3. [Transformações (Transform)](#transformações-transform)
4. [Carga dos Dados (Load)](#carga-dos-dados-load)
5. [Ferramentas e Tecnologias Utilizadas](#ferramentas-e-tecnologias-utilizadas)
6. [Diagrama do Fluxo ETL](#diagrama-do-fluxo-etl)
7. [Agendamento e Automatização](#agendamento-e-automatização)
8. [Problemas Encontrados e Decisões Tomadas](#problemas-encontrados-e-decisões-tomadas)

---

## 📌 Fontes de Dados (Extract)

<details>

Fonte: API oficial do [Taiga](https://taiga.io/)

Tipo de dados: Estruturados (JSON via REST API)

Dados extraídos:

Cards (histórias/tarefas)

Etiquetas (tags)

Status dos cards (colunas Kanban)

Usuários e seus papéis

Sprints e datas

Frequência da extração: 

Autenticação: API Key 

</details>

## 📌 Transformações (Transform)
<details>


***** Disponibilizar as regras de transformação.

Transformações aplicadas aos dados extraídos:

Conversão de datas e timestamps

Cálculo do tempo médio de execução dos cards

Identificação de retrabalho (cards movidos de “feito” para estados anteriores)

Categorização por etiquetas

Mapeamento de usuários com papéis e permissões

Agregações por período (cards criados/finalizados por semana, mês, etc.)

</details>

## 📌 Carga dos Dados (Load)

<details>

Destino: Banco de Dados relacional ou dimensional

(Você pode usar PostgreSQL, MySQL, SQLite, etc.)

Modelo de dados:

Fato: Ações/Tarefas

Dimensões: Usuário, Tempo, Status, Etiqueta

Estratégia de carga: Incremental ou substituição total ?***********************

Ferramentas: 

</details>

## 📌 Ferramentas e Tecnologias Utilizadas

<details>
Linguagens: Java, SQL

Bibliotecas:  datetime, json

Banco de Dados: PostegreSQL

API: 

Dashboard: React

Outros:

DevOps: Jira + GitHub, Docker, CI/CD

</details>

## 📌 Diagrama do Fluxo ETL

<details>

<h2 align="center">🔄 Fluxo do Processo ETL</h2>

<table>
  <tr>
    <td valign="top">
      <pre>
          ┌────────────────────────────────┐
          │        📥 API Taiga            │
          └────────────────────────────────┘
                         ↓
          ┌────────────────────────────────┐
          │ ☕ Extração com Java (REST)    │
          └────────────────────────────────┘
                         ↓
          ┌────────────────────────────────┐
          │ 🔧 Transformação com Java      │
          └────────────────────────────────┘
                         ↓
          ┌────────────────────────────────┐
          │ 💾 Carga no Banco de Dados    │
          └────────────────────────────────┘
                         ↓
          ┌────────────────────────────────┐
          │ 📊 Dashboard + API REST (Java) │
          └────────────────────────────────┘
      </pre>
    </td>
    <td valign="top">
      <table border="1" cellpadding="10">
        <tr>
          <th>Etapa</th>
          <th>Descrição</th>
        </tr>
        <tr>
          <td>📥 <strong>API Taiga</strong></td>
          <td>Fonte de dados com informações dos projetos Kanban</td>
        </tr>
        <tr>
          <td>☕ <strong>Extração com Java</strong></td>
          <td>Uso de Java para consumir dados via REST</td>
        </tr>
        <tr>
          <td>🔧 <strong>Transformação com Java</strong></td>
          <td>Tratamento, cálculos e estruturação de dados</td>
        </tr>
        <tr>
          <td>💾 <strong>Carga no Banco</strong></td>
          <td>Armazenamento em banco de dados relacional ou dimensional</td>
        </tr>
        <tr>
          <td>📊 <strong>Dashboard + API REST</strong></td>
          <td>Exibição dos indicadores e integração com sistemas externos</td>
        </tr>
      </table>
    </td>
  </tr>
</table>

</details>

## 📌 Agendamento e Automatização
Frequência de execução: 

Ferramenta: 

Logs e monitoramento: 

## 📌 Problemas Encontrados e Decisões Tomadas


---

