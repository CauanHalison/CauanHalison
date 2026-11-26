# Olá, eu sou o Cauan Halison 👋

Estudante de **Engenharia de Software** na Universidade Federal do Ceará, com interesse em Ciência de Dados, Inteligência Artificial e Desenvolvimento de Software. Busco aplicar conhecimento técnico em soluções que gerem impacto real.

---

## Sobre mim

- 🎓 Cursando **Engenharia de Software** na UFC
- 🔍 Interesse em **Dados, IA e Desenvolvimento Full Stack**
- 📚 Em constante aprendizado e aberto a novas oportunidades profissionais
- 🌎 Ceará, Brasil

---

## 🛠️ Tecnologias e ferramentas

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring](https://img.shields.io/badge/Spring-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-35495E?style=for-the-badge&logo=vue.js&logoColor=4FC08D)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

---

## 🚀 Projetos em destaque

### Scheduling APP — [Acesse a Aplicação](https://scheduling-app-cauan5.vercel.app/login) | [Acesse o Repositório](https://github.com/CauanHalison/scheduling-api)
Sistema Inteligente de Gestão de Agendas e Reservas de Horários (Fullstack)
Plataforma completa voltada para profissionais que realizam atendimentos (consultas, mentorias e serviços), permitindo configurar tipos de eventos, grade de disponibilidade semanal, bloqueios de agenda e vitrine pública de agendamentos com suporte nativo a múltiplos fusos horários.

#### ⚙️ Backend (API)
API RESTful construída com foco em consistência transacional sob alta concorrência, cache distribuído e processamento assíncrono.
* **Stack**: Java 21, Spring Boot 3.4, Spring Security, Spring Data JPA, PostgreSQL 16, Redis 7, Flyway e Docker.
* **Prevenção de Conflitos (Anti Double-Booking)**: Proteção contra reservas simultâneas no mesmo horário diretamente no PostgreSQL via constraints de exclusão espacial (`btree_gist`) e locks pessimistas (`SKIP LOCKED`) em jobs agendados.
* **Segurança, Cache e Rate Limiting**: Autenticação stateless com JWT (rotação de Refresh Token e blacklist de logout no Redis), além de fluxo *passwordless* via **Magic Link** para convidados protegido por *rate limiting* por IP e e-mail.
* **Notificações e Convites `.ics`**: Envio assíncrono de e-mails de confirmação, cancelamento e lembretes automáticos com anexo de calendário `.ics` gerado via **iCal4j**.
* **Qualidade e CI/CD**: Cobertura com **155 testes automatizados** (unitários e de integração real usando **JUnit 5, Mockito e Testcontainers**) e pipeline de integração e entrega contínua com **GitHub Actions**.

#### 💻 Frontend React (Web App)
Interface moderna e responsiva tanto para o painel administrativo do prestador quanto para a jornada pública de reserva do convidado.
* **Stack**: React 19, Vite, TypeScript, Tailwind CSS v4, TanStack React Query v5, React Hook Form e Zod.
* **Gerenciamento de Estado Assíncrono**: Cache inteligente, paginação, filtros sincronizados com a URL e invalidação automática de disponibilidade com TanStack Query.
* **Sessão Transparente e UX**: Renovação automática de Access Token via interceptors do Axios, calendário interativo localizado (`react-day-picker` + `date-fns`) e layout adaptável para dispositivos móveis.

---

### Bibliotech
Sistema de Gerenciamento de Biblioteca (Fullstack)
Desenvolvi uma solução completa e pronta para produção para controle de bibliotecas, dividida em uma API RESTful robusta e um painel web dinâmico e responsivo. O ecossistema foi desenhado com foco em segurança de dados, alta performance e arquitetura desacoplada.
#### ⚙️ Backend (API) — [Acesse o Repositório](https://github.com/CauanHalison/library-api)
Uma API segura e escalável responsável pelas regras de negócio e persistência dos dados.
* **Stack**: Java 21, Spring Boot 3.4.5, Spring Data JPA, PostgreSQL e Docker.
* **Segurança (OAuth2)**: Implementação de um **Servidor de Autorização (Authorization Server)** e **Servidor de Recursos (Resource Server)** customizados com Spring Security para emissão e validação de tokens JWT, além de suporte a Login Social (Google OAuth2).
* **Consultas Avançadas**: Filtros dinâmicos e paginação inteligente implementados utilizando **JPA Specifications**.
* **Documentação**: Especificação de endpoints de ponta a ponta gerada automaticamente via Swagger UI (OpenAPI).
#### 💻 Frontend Vue.js (Web App) — [Acesse o Repositório](https://github.com/CauanHalison/library-front) 
Uma interface de usuário moderna, rápida e altamente interativa para gerenciamento de livros e autores.
* **Stack**: Vue 3 (Composition API), Vite, TypeScript, Tailwind CSS v4 e Pinia.
* **Autenticação com JWT**: Fluxo seguro de Login e Controle de Sessão integrado ao fluxo OAuth2 do Backend com armazenamento persistido usando Pinia.
* **Experiência do Usuário (UX)**: Layout totalmente responsivo com micro-animações, modais inteligentes e sistema de alerta global para feedback instantâneo de ações.
#### 💻 Frontend React (Web App) — [Acesse o Repositório](https://github.com/CauanHalison/library-front-react) 
Uma interface de usuário moderna, rápida e altamente interativa para gerenciamento de livros e autores.
* **Stack**: React 19, Vite, TypeScript, Tailwind CSS v4 e React Router 7.
* **Autenticação com JWT**: Fluxo seguro de Login e Controle de Sessão integrado ao fluxo OAuth2 do Backend com gerenciamento de estado global via Context API e tokens persistidos no localStorage.
* **Experiência do Usuário (UX)**: Layout totalmente responsivo com micro-animações, modais inteligentes e sistema de alerta global integrado (`AlertContext` + `AlertModal`) para feedback instantâneo de ações.

### [hypnos-data](https://github.com/CauanHalison/hypnos-data-1)
Análise de padrões de estilo de vida que influenciam a qualidade do sono — desenvolvido no **Bootcamp de Ciências de Dados do Atlântico Avanti 2025**.

---

## 🎯 Objetivos e trajetória

Estou em formação como engenheiro de software e busco atuar em áreas com forte demanda técnica, como dados, front-end, back-end e soluções baseadas em IA. Meu objetivo é construir uma carreira sólida em empresas que valorizem inovação e boas práticas de engenharia.

---

## 📫 Contato

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/cauan-halison-arantes)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/CauanHalison)
