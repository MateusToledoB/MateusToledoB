# Olá, sou o Mateus

**Desenvolvedor Backend | Agentes de IA com LangChain e LangGraph | Automação de processos**

Construo backends em Python e agentes de IA que tiram trabalho manual das áreas de negócio e geram resultado medível. Hoje sou Especialista de Sistemas no **Grupo GPS**, desenvolvendo sistemas internos para os setores Jurídico, P&O e Mesa de Controle.

---

## O que eu construo

- **Agentes de IA** com LangChain e LangGraph, integrados a sistemas reais e rodando em produção
- **APIs e backends escaláveis** com FastAPI, arquitetura de microsserviços e mensageria (RabbitMQ)
- **Pipelines com LLMs**: extração com structured output, validação automática e controle de custo por chamada
- **Automação de processos (RPA)** com foco em redução de custo e eficiência operacional
- **Interfaces em Next.js** para as ferramentas que desenvolvo

## Resultados

- Sistema de bots em fila para tratamento de ponto: **130 mil tratamentos/mês** (70% do volume da regional), **R$ 56 mil de economia mensal** e **ROI de 6,6x**
- Análise de atestados médicos com LLM de visão e validação em cascata (CPF, autenticidade via QR Code)
- Disparador de mensagens com assistente de IA que decide quem recebe e personaliza cada envio

## Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langgraph&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat&logo=rabbitmq&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat&logo=selenium&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)

## Projetos em destaque

**Agente jurídico** *(em desenvolvimento)*
Agente em LangGraph que analisa processos trabalhistas cruzando os documentos do processo com os dados do colaborador. Entrega resumo, análise de risco, pontos de atenção e base da defesa, com orquestração em filas e saída estruturada.

**TecHub P&O**
Plataforma interna que centraliza os fluxos de P&O e do Jurídico em um único backend, com módulos de chamados, acompanhamento de processos e audiências, controle de pagamentos, mentorias e gestão de usuários com controle de acesso por roles.

**Monólito modular:** um só deploy e um só banco, mas com o código dividido em módulos de domínio independentes. Cada módulo tem seus próprios models, schemas, rotas, regras de negócio e acesso a dados (`routes → services → repositories`). Para criar um módulo novo, basta seguir a mesma estrutura e registrar o router. Isso mantém a simplicidade de operar um único sistema, com fronteiras claras o bastante para separar um módulo em serviço próprio se um dia for preciso.

**Stack e infraestrutura:**
- **FastAPI** + **PostgreSQL**, com SQLAlchemy e **Alembic** (60 migrations versionadas)
- **Camada de infraestrutura isolada** (banco, e-mail SMTP, storage e Microsoft Teams), que nunca depende das regras de negócio
- **Autenticação JWT** e rate limiting
- **Arquivos em storage S3-compatível** (Garage) e notificações via webhooks do Teams
- **Configuração centralizada** em um único arquivo de settings, **métricas Prometheus** em `/metrics` e deploy com **Docker** via Coolify

## Estudando agora

- Agentes multietapa e orquestração com LangGraph
- Engenharia de Software (bacharelado, UNIASSELVI)

## Contato

- [LinkedIn](https://www.linkedin.com/in/mateus-toledo-benkenstein-2139a4266/)
- [mtoledobenks@gmail.com](mailto:mtoledobenks@gmail.com)
