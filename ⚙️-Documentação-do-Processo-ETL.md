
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

<detail>

Fonte: API oficial do [Taiga](https://taiga.io/)

Tipo de dados: Estruturados (JSON via REST API)

Dados extraídos:

Cards (histórias/tarefas)

Etiquetas (tags)

Status dos cards (colunas Kanban)

Usuários e seus papéis

Sprints e datas

Frequência da extração: (Você pode definir: diária, em tempo real, etc.)

Autenticação: Token OAuth2 ou API Key (Você precisa inserir como está autenticando.)
</detail>

## 📌 Transformações (Transform)
- Limpeza:
- Conversões:
- Regras aplicadas:
- Enriquecimento:

## 📌 Carga dos Dados (Load)
- Destino final:
- Tipo de carga:
- Estratégia de armazenamento:

## 📌 Ferramentas e Tecnologias Utilizadas
- Linguagens:
- Bibliotecas:
- Plataformas e serviços:

## 📌 Diagrama do Fluxo ETL
> Insira aqui um diagrama (imagem ou link).  
> Exemplo: `Fonte ➝ Transformação ➝ Banco de Dados`

## 📌 Agendamento e Automatização
- Frequência:
- Ferramenta usada para agendamento:

## 📌 Problemas Encontrados e Decisões Tomadas
> Liste os principais desafios técnicos e como foram solucionados.

---

