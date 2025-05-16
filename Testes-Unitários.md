# Visão Geral
Será adotada uma padronização para a implementação de testes unitários, com foco na validação segura e isolada da lógica de negócio das classes de Service, 
seguindo práticas de TDD/BDD. No back-end, serão utilizados JUnit e Mockito; no front-end, o Vitest. 
A documentação dos métodos será feita com Javadoc, e o SonarQube será empregado para garantir a qualidade do código. 
Todos os métodos relevantes deverão ter cobertura adequada de testes.

# Implementação

## Frontend
No Vue.js, o Vitest é usado para testar componentes, funções e lógica de forma isolada, garantindo que cada parte do seu código funcione corretamente. 
O Vitest é uma ferramenta de testes moderna que funciona perfeitamente com projetos que usam Vite e Vue.js. Ele permite criar testes unitários de forma rápida, simples e com excelente desempenho.
Para realizar a implementação é necessária a instalação atráves do Node Package Manager (NPM).

``` npm
npm install -D vitest
```

### Demonstração do package.json


``` json
{
  "scripts": {
    "test": "vitest"
  }
}
```

### Execução dos testes

Para executar os testes de maneira local no Vue.js é necessário utilizar o comando de execução do NPM

`npm run test`



### Estruturação dos testes
No código abaixo se encontra como deve estar estruturado o teste exatamente, lembrando que caso venha a ocorrer algum problema com o teste durante o desenvolviemnto, como caso o mesmo deixe de funcionar, é de responsabilidade do próprio Dev solucioná-lo antes de dar continuidade ao desenvolvimento de outras tasks.

por padrão o nome do teste deve ser em inglês, se atentando sempre a coerencia e a descrição sucinta porém entendivel do que deve ocorrer neste teste.

``` javascript
import { assert, test } from 'vitest'
import {method} from '../java/method' //importação do método a ser testado

test("test that tests and gets results", () => {
    //Arrange: Definir as variaveis e/ou mocks
    //Act: executar os métodos
    //Asserts: verfificar os resutados obtidos com os esperados.
}
```
Para a criação de um novo teste navegue até a pasta de testes no Frontend do projeto, e lá crie o teste para o arquivo desejado, dentro do teste não esqueça de importar o método desejado conforme demonstra o código acima. 

### Boas práticas e regras para os testes
* Cada teste deve cobrir um comportamento ou cenário específico.
* Manter sempre o padrão Arrange, Act, Asserts (AAA)
* Mockar dependências externas



## Backend
Para o backend basta utilizar o pacote de dependências spring-boot-starter-test, o mesmo ja reúne todas as ferramentas e bibliotecas necessárias com por exemplo Mockito, Junit e Assertj para escrevere executar testes automatizados em aplicações Java, assim simplificando a criação e configuração de testes.
Para realizar a instalação basta adicionar a dependência ao Arquivo POM.xml

### Demonstração no POM.xml
``` xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-test</artifactId>
  <scope>test</scope>
</dependency>
```
### Execução dos testes

Para Executar os testes é necessário rodar o comando de testes do maven que está sendo utilizado como gerenciador de dependências, ferramentas e bibliotecas dentro do projeto Vision.


`mvn test`

### Estruturação de testes
No código abaixo se encontra como deve estar estruturado o teste exatamente, lembrando que caso venha a ocorrer algum problema com o teste durante o desenvolviemnto, como caso o mesmo deixe de funcionar, é de responsabilidade do próprio Dev solucioná-lo antes de dar continuidade ao desenvolvimento de outras tasks.

Por padrão o nome do teste deve ser em inglês, se atentando sempre a coerencia e a descrição sucinta porém entendivel do que deve ocorrer neste teste.

```java
@Test
@DisplayName("test that tests and gets results")
void test() {
    //Arrange: Definir as variaveis e/ou mocks
    //Act: executar os métodos
    //Asserts: verfificar os resutados obtidos com os esperados.
}
```
Para a criação de um novo teste vá até a pasta de testes no backend do projeto spring-boot, e lá crie um novo arquivo de testes para a classe escolhida

### Boas práticas e regras para os testes 
* Teste apenas uma responsabilidade por método
* Cubra cenários positivos e negativos
* Utilização corretas dos mocks
* Use assertAll para validar múltiplas condições no mesmo teste
* Código Limpo e organizado