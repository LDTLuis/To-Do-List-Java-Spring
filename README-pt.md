# To-Do List API com Java e Spring Boot

## Descrição

Esta é uma API RESTful simples para gerenciar uma lista de tarefas (To-Do List), construída com Java e o ecossistema Spring. A aplicação permite realizar operações básicas de CRUD (Criar, Ler, Atualizar e Deletar) para as tarefas.

As tarefas são ordenadas por prioridade (da maior para a menor) e, em seguida, por nome (em ordem alfabética).

## Tecnologias Utilizadas

* **Linguagem:** Java 17
* **Framework:** Spring Boot 3.5.4
* **Persistência de Dados:** Spring Data JPA
* **Banco de Dados:**
    * MySQL (Ambiente de Produção)
    * H2 Database (Ambiente de Teste)
* **Gerenciador de Dependências:** Maven
* **Documentação da API:** SpringDoc OpenAPI (Swagger)

## Práticas Adotadas

* **Arquitetura em Camadas:** O projeto é dividido em camadas de Controller, Service e Repository para separar as responsabilidades.
* **API RESTful:** A API segue os princípios do design REST para a manipulação de recursos.
* **Injeção de Dependências:** Utilização do mecanismo de injeção de dependências do Spring para gerenciar os componentes da aplicação.
* **Validação de Dados:** As entradas da API são validadas usando o Spring Validation.
* **Maven Wrapper:** O projeto inclui o Maven Wrapper (`mvnw`), o que facilita a execução e o build do projeto sem a necessidade de uma instalação manual do Maven.

## Como Executar

1.  **Pré-requisitos:**
    * JDK 17 ou superior.
    * Um servidor de banco de dados MySQL em execução.

2.  **Configuração:**
    * Clone o repositório para a sua máquina local.
    * Configure as credenciais do seu banco de dados MySQL no arquivo `src/main/resources/application.properties`.

3.  **Execução:**
    * Abra um terminal na pasta raiz do projeto.
    * Execute o seguinte comando para iniciar a aplicação:
        ```bash
        ./mvnw spring-boot:run
        ```
    * A aplicação estará disponível em `http://localhost:8080`.

4.  **Documentação da API:**
    * Após iniciar a aplicação, você pode acessar a documentação interativa da API (Swagger UI) no seguinte endereço:
        `http://localhost:8080/swagger-ui.html`

## API Endpoints

A API expõe os seguintes endpoints no recurso `/todos`.

---

### **POST** `/todos`

Cria uma nova tarefa. Você deve enviar um objeto JSON no corpo da requisição.

* **Exemplo de corpo da requisição (JSON):**
    ```json
    {
      "nome": "Estudar Spring Boot",
      "descricao": "Concluir o curso de API REST da Udemy",
      "realizado": false,
      "prioridade": 1
    }
    ```

---

### **GET** `/todos`

Lista todas as tarefas cadastradas, ordenadas por prioridade e nome.

---

### **PUT** `/todos`

Atualiza uma tarefa existente. Você deve enviar o objeto JSON completo, incluindo o `id` da tarefa que deseja alterar.

* **Exemplo de corpo da requisição (JSON):**
    ```json
    {
      "id": 1,
      "nome": "Estudar Spring Boot e Testes",
      "descricao": "Concluir o curso de API REST da Udemy e criar testes unitários.",
      "realizado": false,
      "prioridade": 2
    }
    ```

---

### **DELETE** `/todos/{id}`

Deleta uma tarefa específica com base no `id` fornecido na URL.

* **Exemplo de uso:**
    * Para deletar a tarefa com `id = 1`, faça uma requisição `DELETE` para: `http://localhost:8080/todos/1`
