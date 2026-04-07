# 🧪 Projeto QA - API REST com Testes Unitários

## 📌 Sobre o projeto

Este projeto consiste em uma API REST desenvolvida com **Spring Boot**, com foco na aplicação de **testes unitários utilizando MockMvc**.

A API permite o gerenciamento de itens, incluindo criação, consulta, busca por nome e remoção.

---

## 🎯 Objetivo

Demonstrar na prática:

* implementação de endpoints REST
* validação de regras de negócio
* criação de testes unitários
* execução de testes com Maven

---

## ⚙️ Tecnologias utilizadas

* Java 11+
* Spring Boot
* Maven
* JUnit 5
* MockMvc
* Jackson (JSON/XML)

---

## 📂 Estrutura do projeto

```
java-rest-api/
│
├── src/main/java/com/example/demo
│   ├── controller/ApiController.java
│   ├── model/Item.java
│   └── DemoApplication.java
│
├── src/test/java/com/example/demo/controller
│   └── ApiControllerTest.java
│
└── pom.xml
```

---

## 🔗 Endpoints da API

### ✔ Criar item

```
POST /api/items
```

### ✔ Listar todos os itens

```
GET /api/items
```

### ✔ Buscar item por ID

```
GET /api/items/{id}
```

### ✔ Buscar item por nome

```
GET /api/items/search/{name}
```

### ✔ Deletar item

```
DELETE /api/items/{id}
```

---

## 📌 Regras de negócio

* ID é gerado automaticamente
* Nome do item é obrigatório
* Busca retorna 404 se item não existir
* Exclusão retorna erro se item não existir

---

## 🧪 Testes unitários

Os testes foram implementados utilizando **MockMvc**, simulando requisições HTTP para validar o comportamento da API.

### ✔ Cenários testados

* criação de item com sucesso
* busca por ID existente
* busca por item inexistente (404)
* busca por nome
* exclusão de item
* exclusão de item inexistente
* validação de erros

---

## 🚀 Como executar o projeto

### Executar a aplicação

```bash
mvn spring-boot:run
```

A API será iniciada em:

```
http://localhost:8080
```

---

## 🧪 Como executar os testes

```bash
mvn test
```

---

## 📊 Resultado dos testes

Todos os testes foram executados com sucesso:

```bash
Tests run: 7, Failures: 0, Errors: 0
BUILD SUCCESS
```

---
![img.png](img.png)


---


