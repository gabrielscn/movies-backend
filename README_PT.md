# 🎬 Movies Backend

[![Java](https://img.shields.io/badge/Java-26-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.1.0-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)](https://spring.io/projects/spring-boot)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Maven](https://img.shields.io/badge/Maven-Build-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white)](https://maven.apache.org/)

> API RESTful desenvolvida com Java 26, Spring Boot 4.1.0 e MongoDB para gerenciamento de catálogo de filmes e avaliações (`reviews`).

🌎 **Idioma / Language:** [English](README.md) | [Português](README_PT.md)

---

## 📋 Sumário

- [Sobre o Projeto](#-sobre-o-projeto)
- [Funcionalidades](#-funcionalidades)
- [Tecnologias Utilizadas](#-tecnologias-utilizadas)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Pré-requisitos](#-pré-requisitos)
- [Variáveis de Ambiente](#-variáveis-de-ambiente)
- [Como Executar](#-como-executar)
- [Endpoints da API](#-endpoints-da-api)
- [Executando os Testes](#-executando-os-testes)
- [Autor](#-autor)

---

## 💡 Sobre o Projeto

O **Movies Backend** é um serviço backend estruturado em camadas (**Controller**, **Service**, **Repository** e **Model**) utilizando Spring WebMVC e Spring Data MongoDB. As credenciais de conexão com o banco são gerenciadas por variáveis de ambiente com suporte nativo a arquivos `.env` através da biblioteca `springboot4-dotenv`.

---

## ✨ Funcionalidades

- Gerenciamento do catálogo de filmes (`Movie`, `MovieController`, `MovieService`, `MovieRepository`)
- Gerenciamento de avaliações (`Review`, `ReviewController`, `ReviewService`, `ReviewRepository`)
- Integração com banco em nuvem MongoDB Atlas (`mongodb+srv://`)
- Carregamento automático de variáveis via arquivo `.env` com `springboot4-dotenv`

---

## 🛠 Tecnologias Utilizadas

- **Linguagem:** Java 26
- **Framework:** Spring Boot 4.1.0 (WebMVC, Data MongoDB, DevTools)
- **Banco de Dados:** MongoDB
- **Build e Dependências:** Apache Maven (com Maven Wrapper)
- **Utilitários:** Lombok, `springboot4-dotenv`

---

## 📂 Estrutura do Projeto

```text
movies-backend/
├── movies.json
└── movies/
    ├── src/
    │   ├── main/
    │   │   ├── java/io/Gabrielmovies/movies/
    │   │   │   ├── MoviesApplication.java
    │   │   │   ├── Movie.java
    │   │   │   ├── MovieController.java
    │   │   │   ├── MovieService.java
    │   │   │   ├── MovieRepository.java
    │   │   │   ├── Review.java
    │   │   │   ├── ReviewController.java
    │   │   │   ├── ReviewService.java
    │   │   │   └── ReviewRepository.java
    │   │   └── resources/
    │   │       └── application.properties
    │   └── test/
    │       └── java/io/Gabrielmovies/movies/
    │           └── MoviesApplicationTests.java
    └── pom.xml
```

---

## ⚙️ Pré-requisitos

- **JDK 26** instalado e configurado no `PATH`
- Um cluster ou instância do **MongoDB** (ex.: MongoDB Atlas)
- **Git**

---

## 🔐 Variáveis de Ambiente

A aplicação monta a URI de conexão no arquivo `src/main/resources/application.properties`:

```properties
spring.application.name=movies
server.port=8081
spring.mongodb.uri=mongodb+srv://${MONGO_USER}:${MONGO_PASSWORD}@${MONGO_DATABASE}
```

Crie um arquivo `.env` dentro da pasta `movies/` com as seguintes variáveis:

| Variável | Descrição | Exemplo |
| :--- | :--- | :--- |
| `MONGO_USER` | Usuário de acesso ao MongoDB | `movies_user` |
| `MONGO_PASSWORD` | Senha do usuário no MongoDB | `sua_senha_segura` |
| `MONGO_DATABASE` | Host do cluster e nome do banco (`host/database`) | `cluster0.xxxxx.mongodb.net/movies` |

---

## 🚀 Como Executar

### 1. Clone o repositório

```bash
git clone https://github.com/gabrielscn/movies-backend.git
cd movies-backend/movies
```

### 2. Configure as variáveis de ambiente

Crie um arquivo `.env` em `movies-backend/movies/.env`:

```env
MONGO_USER=seu_usuario
MONGO_PASSWORD=sua_senha
MONGO_DATABASE=seu-cluster.mongodb.net/movies
```

### 3. Execute a aplicação

No Linux / macOS:

```bash
./mvnw spring-boot:run
```

No Windows:

```cmd
.\mvnw.cmd spring-boot:run
```

A API será iniciada na porta **`8081`** (`http://localhost:8081`).

---

## 📌 Endpoints da API

| Recurso | Controller | Descrição |
| :--- | :--- | :--- |
| Filmes | `MovieController` | Consulta e gerenciamento de filmes |
| Avaliações | `ReviewController` | Criação e consulta de reviews vinculadas a filmes |

> **Nota:** Consulte as anotações `@RequestMapping` em `MovieController.java` e `ReviewController.java` para os caminhos exatos das rotas.

---

## 🧪 Executando os Testes

```bash
./mvnw test
```

*(No Windows, utilize `.\mvnw.cmd test`.)*
