
# 📘 Documentação Técnica – Dog API Tests

Esta wiki foi criada para centralizar toda a documentação técnica do projeto **Dog API Tests**, com foco em escalabilidade, reuso de código e padronização da automação de testes de API.

---

## 🧱 Arquitetura de Testes

A arquitetura do projeto foi pensada para ser **escalável**, permitindo a evolução da suíte de testes sem perda de organização ou aumento da complexidade. As principais decisões visam:

- Separação clara entre responsabilidades (Lógica, configurações, testes).
- Reutilização de código com segurança e padronização.
- Centralização de configurações comuns para evitar duplicidade.

A estrutura modular facilita a adição de novos endpoints ou novos testes com o mínimo de esforço e maior controle de qualidade.

---

## 🔁 Padrão de Reuso e Componentes

Três componentes centrais garantem o reuso de código e consistência entre os testes:

### 🔹 `RequestSpecFactory`
Classe responsável por configurar e fornecer uma **RequestSpecification** padrão para todas as chamadas. Define o `baseURI`, tipo de conteúdo e política de log.

```java
public class RequestSpecFactory {
    public static RequestSpecification create() {
        return new RequestSpecBuilder()
            .setBaseUri("https://dog.ceo/api")
            .setAccept(ContentType.JSON)
            .log(LogDetail.ALL)
            .build();
    }
}
```

### 🔹 `ResponseSpecFactory`
Centraliza a validação padrão das respostas como tempo de resposta e formato esperado. O exemplo abaixo se refere à uma spec de sucesso. Entretanto, funções adicionais podem ser criadas para cenários alternativos.

```java
public class ResponseSpecFactory {
    public static ResponseSpecification success() {
        return new ResponseSpecBuilder()
            .expectStatusCode(200)
            .expectContentType(ContentType.JSON)
            .expectResponseTime(lessThan(2000L))
            .build();
    }
}
```

### 🔹 `DogApiClient`
Classe que abstrai os endpoints da API, encapsulando a lógica de chamada. Isso mantém os testes limpos e focados na validação.

```java
public class DogApiClient {
    private static final RequestSpecification REQ = RequestSpecFactory.create();

    public static Response listBreeds() {
        return given().spec(REQ).get("/breeds/list/all");
    }

    public static Response getBreedImages(String breed) {
        return given().spec(REQ).get("/breed/{b}/images", breed);
    }

    public static Response getRandomImage() {
        return given().spec(REQ).get("/breeds/image/random");
    }
}
```

---

## 🧪 BaseTest

Todos os testes herdam de uma **classe base de testes**, que centraliza configurações e evita duplicidade, como importações repetidas, validações padrão e customizações.

Essa estratégia favorece:

- Redução de código repetido
- Facilidade para aplicar alterações globais
- Testes mais limpos e legíveis

---

## 🚀 Estratégia de Automação

- Cada endpoint validado tem seu próprio teste.
- Validações seguem três pilares: status, conteúdo e tempo de resposta.
- Para o endpoint `/breeds/list/all`, é feita **validação de contrato JSON Schema**.

---

## 🧪 Boas Práticas Adotadas

- Nomenclatura semântica para métodos e arquivos
- Organização por camadas (factories, clients, tests)
- Isolamento entre lógica de requisição e validações
- Execução automatizada contínua no GitHub Actions
- Relatórios centralizados com Allure

---

## 🧾 Contribuindo com o Projeto

Checklist básico para contribuir:

1. Crie uma nova branch: `feature/nome-da-feature` ou `fix/ajuste-alguma-coisa`
2. Escreva os testes de forma clara e seguindo o padrão
3. Rode os testes localmente com `mvn clean test`
4. Gere o relatório local
5. Envie o PR e aguarde os testes da pipeline
6. Atualize a Wiki se necessário

---

## 📌 Observações

- A arquitetura atual permite que a suíte evolua para um projeto de **testes end-to-end**, **integração com CI/CD**, ou **testes multiplataforma**.
- O padrão adotado é simples o suficiente para iniciantes, mas robusto para projetos em escala.
