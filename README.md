# Plataforma de Blog
> **Status do projeto:** em construção.
Projeto em desenvolvimento para criar uma plataforma de blog com Java e Spring Boot.
## O que já foi criado
- Estrutura inicial de uma aplicação Spring Boot.
- Projeto Maven configurado com Java 21.
- Dependências preparadas para:
  - API REST com Spring Web MVC.
  - Persistência de dados com Spring Data JPA.
  - Segurança com Spring Security.
  - Banco PostgreSQL.
- Ambiente Docker Compose com:
  - PostgreSQL.
  - pgAdmin.
  - Volumes persistentes para os dados.
- Aplicação principal configurada para inicialização pelo Spring Boot.
- Teste inicial de carregamento do contexto Spring.
## Tecnologias
- Java 21
- Spring Boot 4.2.0
- Spring Web MVC
- Spring Data JPA
- Spring Security
- PostgreSQL
- pgAdmin
- Docker Compose
- Maven Wrapper
## Estrutura do projeto
```text
Project-Java-Spring-Boot-Blog-Plataform/
├── Blog_Plataform/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   └── resources/
│   │   └── test/
│   ├── compose.yaml
│   ├── mvnw
│   └── pom.xml
└── README.md
```
## Próximos passos previstos
- Criar o modelo de domínio da plataforma.
- Implementar entidades e repositórios JPA.
- Desenvolver os endpoints da API.
- Configurar autenticação e autorização.
- Adicionar regras de criação, edição e publicação de posts.
- Implementar testes para os recursos da API.
- Documentar o uso dos endpoints.
## Pré-requisitos
- Java 21
- Docker e Docker Compose
## Executando o projeto
> A configuração de conexão da aplicação com o PostgreSQL ainda está sendo implementada. Por isso, a inicialização completa da aplicação e o teste de contexto exigirão as propriedades de datasource do Spring.
### 1. Iniciar o banco PostgreSQL e o pgAdmin
Na pasta `Blog_Plataform`, execute:
```bash
docker compose up -d
```
Os serviços serão iniciados com os seguintes padrões:
| Serviço | Endereço padrão |
| --- | --- |
| PostgreSQL | `localhost:5432` |
| pgAdmin | `http://localhost:5050` |
Credenciais padrão do Docker Compose:
| Variável | Valor padrão |
| --- | --- |
| `POSTGRES_USER` | `postgres` |
| `POSTGRES_PASSWORD` | `changeme` |
| `PGADMIN_DEFAULT_EMAIL` | `pgadmin4@pgadmin.org` |
| `PGADMIN_DEFAULT_PASSWORD` | `admin` |
Se desejar, as configurações podem ser alteradas por variáveis de ambiente ou por um arquivo `.env`.
### 2. Executar a aplicação
```bash
cd Blog_Plataform
./mvnw spring-boot:run
```
No Windows, use:
```bat
cd Blog_Plataform
mvnw.cmd spring-boot:run
```
### 3. Executar os testes
```bash
cd Blog_Plataform
./mvnw test
```
