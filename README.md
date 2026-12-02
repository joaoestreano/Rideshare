# RideShare

**Plataforma demonstrativa de mobilidade urbana com solicitação de corridas, geolocalização em tempo real e gerenciamento de motoristas.**

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![Mobile](https://img.shields.io/badge/mobile-React%20Native-blue)
![Backend](https://img.shields.io/badge/backend-NestJS-red)
![Database](https://img.shields.io/badge/database-PostgreSQL%20%2B%20PostGIS-blue)
![Language](https://img.shields.io/badge/language-TypeScript-blue)
![License](https://img.shields.io/badge/license-MIT-green)

---

## Sobre o projeto

O RideShare é um projeto de desenvolvimento de uma plataforma demonstrativa de mobilidade urbana, composta por um aplicativo mobile para Android e uma infraestrutura backend responsável pelo gerenciamento de usuários, motoristas, localização e solicitações de corridas.

O sistema busca reproduzir os principais fluxos de funcionamento de uma plataforma de transporte, explorando conceitos de arquitetura de software, geolocalização, comunicação em tempo real, processamento de solicitações e segurança de aplicações.

O projeto possui finalidade educacional e de portfólio, não realizando operações comerciais ou cobranças reais.

## Objetivos

- Desenvolver uma aplicação mobile funcional para Android.
- Implementar uma API REST escalável e modular.
- Trabalhar com dados geográficos utilizando PostgreSQL e PostGIS.
- Implementar comunicação em tempo real com Socket.IO.
- Desenvolver um mecanismo de seleção automática de motoristas.
- Implementar autenticação e autorização.
- Criar um painel administrativo web.
- Aplicar boas práticas de arquitetura, testes e segurança.
- Disponibilizar o backend em ambiente publicado.
- Documentar o desenvolvimento e apresentar uma demonstração funcional.

## Funcionalidades

### Passageiros

- Cadastro e autenticação.
- Gerenciamento de perfil.
- Seleção do modo passageiro.
- Visualização de mapas e localização atual.
- Definição de origem e destino.
- Solicitação de corridas.
- Acompanhamento do motorista em tempo real.
- Visualização do estado da corrida.
- Histórico de corridas.

### Motoristas

- Cadastro e gerenciamento de informações.
- Seleção do modo motorista.
- Controle de disponibilidade.
- Compartilhamento de localização.
- Recebimento de solicitações de corrida.
- Aceitação ou recusa de ofertas.
- Visualização de informações da corrida.
- Atualização do estado da viagem.

### Sistema de corridas

- Registro de solicitações.
- Busca por motoristas disponíveis.
- Seleção automática do motorista disponível mais próximo.
- Envio de ofertas de corrida.
- Janela de 15 segundos para resposta do motorista.
- Controle de estados da corrida.
- Comunicação em tempo real.
- Registro do histórico de solicitações e viagens.

### Administração

- Painel administrativo web.
- Endpoints administrativos protegidos.
- Gerenciamento e consulta de usuários.
- Consulta de motoristas.
- Monitoramento de corridas.
- Visualização de informações operacionais.

## Arquitetura

O projeto será organizado em módulos independentes, mantendo separação de responsabilidades entre interface mobile, regras de negócio, persistência e comunicação em tempo real.

### Componentes principais

| Componente | Responsabilidade |
|---|---|
| Mobile App | Interface e experiência dos usuários |
| Backend API | Regras de negócio e endpoints REST |
| Realtime Gateway | Comunicação em tempo real |
| PostgreSQL | Persistência de dados |
| PostGIS | Consultas e operações geográficas |
| Prisma | Acesso e gerenciamento do banco |
| Admin Panel | Administração da plataforma |
| Google Maps | Mapas, geocodificação e rotas |

### Fluxo simplificado de solicitação

1. O passageiro informa origem e destino.
2. O backend registra a solicitação.
3. O sistema consulta os motoristas disponíveis.
4. A localização geográfica é utilizada para identificar o motorista mais próximo.
5. O sistema envia uma oferta ao motorista selecionado.
6. O motorista possui 15 segundos para responder.
7. Caso não haja resposta ou a oferta seja recusada, o sistema poderá procurar outro motorista.
8. Após a aceitação, a corrida é confirmada.
9. O passageiro acompanha o motorista em tempo real.
10. A corrida é finalizada e registrada no histórico.

## Tecnologias

### Aplicativo mobile
- React Native
- TypeScript
- Expo

### Backend
- Node.js
- NestJS
- TypeScript
- Socket.IO
- JWT
- Refresh Tokens

### Banco de dados
- PostgreSQL
- PostGIS
- Prisma ORM

### Testes e infraestrutura
- Jest
- Supertest
- Docker
- GitHub Actions

### Serviços externos
- Google Maps Platform

## Estrutura do projeto

```text
rideshare/
│
├── apps/
│   ├── mobile/              # Aplicativo Android
│   ├── admin/               # Painel administrativo web
│   └── api/                 # Backend NestJS
│
├── packages/
│   └── shared/              # Tipos e contratos compartilhados
│
├── docs/
│   ├── architecture/        # Documentação arquitetural
│   ├── diagrams/            # Diagramas do sistema
│   ├── api/                 # Documentação da API
│   ├── database/            # Modelagem do banco
│   └── decisions/           # ADRs
│
├── infrastructure/
│   ├── docker/              # Configurações Docker
│   └── deployment/          # Configurações de publicação
│
├── .github/
│   ├── ISSUE_TEMPLATE/
│   ├── workflows/
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── CONTRIBUTING.md
│
├── docker-compose.yml
├── .gitignore
├── .env.example
├── README.md
└── LICENSE
```

## Requisitos para execução

- Node.js em versão LTS compatível com as dependências.
- npm.
- Docker e Docker Compose.
- Expo CLI através do ambiente de desenvolvimento Expo.
- Android Studio ou dispositivo Android.
- Chave de API do Google Maps Platform.

## Configuração do ambiente

### 1. Clonar o repositório

```bash
git clone https://github.com/SEU-USUARIO/rideshare.git
cd rideshare
```

### 2. Configurar variáveis de ambiente

Utilize o arquivo `.env.example` como referência.

```bash
cp .env.example .env
```

Configure as credenciais e serviços necessários antes de iniciar a aplicação.

### 3. Iniciar a infraestrutura

```bash
docker compose up -d
```

### 4. Instalar dependências

A instalação será realizada conforme a organização definitiva dos workspaces do projeto.

### 5. Executar as aplicações

Os comandos específicos de inicialização serão documentados nos diretórios de cada aplicação.

## Segurança

O projeto adotará práticas de segurança, incluindo:

- Autenticação com JWT.
- Rotação e validação de refresh tokens.
- Controle de permissões por perfil.
- Proteção dos endpoints administrativos.
- Validação de entradas.
- Proteção contra acessos não autorizados.
- Armazenamento seguro de credenciais.
- Gerenciamento de variáveis sensíveis por ambiente.
- Validação de propriedade e autorização nas operações.
- Proteção dos canais de comunicação em tempo real.

## Testes

A qualidade será verificada através de:

- Testes unitários.
- Testes de integração.
- Testes de endpoints.
- Testes de autenticação e autorização.
- Testes de regras de negócio.
- Testes de integração com comunicação em tempo real.
- Testes dos fluxos principais de corrida.

## Metodologia de desenvolvimento

O desenvolvimento será organizado em etapas incrementais, utilizando GitHub Projects para planejamento, acompanhamento e priorização das atividades.

### Padrão de commits

Será utilizado Conventional Commits.

Exemplos:

```text
feat(auth): implementa autenticação de usuários
feat(rides): adiciona solicitação de corrida
fix(location): corrige atualização de localização
refactor(users): reorganiza módulo de usuários
test(auth): adiciona testes de autenticação
docs(readme): atualiza documentação inicial
chore(docker): configura ambiente de desenvolvimento
```

### Pull Requests

As alterações deverão ser submetidas por Pull Requests, contendo:

- Descrição da alteração.
- Issue relacionada.
- Evidências de funcionamento quando aplicável.
- Testes realizados.
- Impactos em outras partes do sistema.

## Documentação

A documentação técnica será mantida em `docs/`, contemplando:

- Requisitos funcionais e não funcionais.
- Arquitetura do sistema.
- Diagramas de componentes e sequência.
- Modelagem do banco de dados.
- Contratos e documentação da API.
- Decisões arquiteturais.
- Configuração do ambiente.
- Estratégia de testes.
- Processo de publicação.

## Escopo e limitações

O RideShare é uma aplicação demonstrativa.

Não fazem parte do escopo inicial:

- Cobranças reais.
- Processamento de pagamentos.
- Operação comercial de transporte.
- Integração com serviços financeiros.

## Licença

Este projeto está licenciado sob a licença MIT. Consulte o arquivo `LICENSE` para obter mais informações.

---

**RideShare — Projeto de engenharia de software e mobilidade urbana.**
