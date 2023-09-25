# Testes em Java Spring Boot

## **1. Introdução**

Testes são essenciais para qualquer aplicação de software. Eles permitem que você verifique se o seu código está funcionando conforme o esperado e ajuda a identificar e corrigir bugs antes que eles cheguem aos usuários.

### **Importância dos Testes**

Os testes são essenciais para qualquer aplicação de software. Eles ajudam a garantir que o seu código esteja funcionando corretamente e ajuda a identificar e corrigir bugs antes que eles cheguem aos usuários.

Os testes são importantes por vários motivos:

* **Garantir a qualidade**: Os testes ajudam a garantir que o software funcione conforme esperado. Eles identificam erros e problemas que podem causar uma má experiência do usuário ou até mesmo falhas do sistema.
* **Avaliar o design**: Os testes também podem ser usados para avaliar a qualidade do design de software. Eles ajudam a identificar problemas de design que podem levar a erros ou problemas de desempenho.
* **Evitar erros**: Os testes ajudam a evitar erros no software. Eles podem identificar erros antes que eles cheguem aos usuários, o que pode economizar tempo e dinheiro.

### **Tipos de Testes**

Em Java Spring Boot, existem 3 (três) tipos principais de testes:  
* **Testes de Unidade**: Também, chamado de Testes Unitários são usados para testar unidades individuais de código, como classes, métodos ou funções. Eles são geralmente os testes mais rápidos e fáceis de escrever e executar.

* **Testes de Integração**: são usados para testar como diferentes unidades de código interagem entre si. Eles são geralmente mais complexos do que testes unitários, mas ainda são relativamente rápidos e fáceis de escrever e executar.

* **Testes de Sistema**: são usados para testar toda a aplicação como um todo. Eles são geralmente os testes mais complexos e demorados, mas são essenciais para garantir que a aplicação esteja funcionando corretamente.

### **Como escrever testes**

* Para escrever testes em Java Spring Boot, você pode usar a biblioteca JUnit. A JUnit é uma biblioteca de testes de código aberto que é amplamente usada em Java.  
* Para escrever um **teste unitário**, você deve criar uma classe de teste que herda de JUnit5. Em seguida, você pode escrever métodos de teste que começam com a palavra-chave `@Test`.  
* Por exemplo, o seguinte código mostra um teste unitário simples que verifica se o método `add()` de uma classe `Calculator` está funcionando corretamente:

```java
public class CalculatorTest {

    @Test
    public void testAdd() {
        Calculator calculator = new Calculator();
        int expected = 5;
        int actual = calculator.add(2, 3);

        assertEquals(expected, actual);
    }
}
```

* Para escrever um **teste de integração**, você pode usar a biblioteca Spring Boot Test. A Spring Boot Test fornece uma variedade de recursos que facilitam a escrita de testes de integração.  
* Por exemplo, o seguinte código mostra um teste de integração que verifica se um endpoint HTTP está retornando o resultado esperado:  

```java
@SpringBootTest
class MyControllerTest {

    @Autowired
    private MyController controller;

    @Test
    public void testIndex() {
        ResponseEntity<String> response = controller.index();

        assertEquals(HttpStatus.OK, response.getStatusCode());
        assertEquals("Hello, world!", response.getBody());
    }
}
```

* Para escrever um **teste de sistema**, você pode usar a biblioteca Spring Boot Test ou uma biblioteca de testes de sistema de terceiros. 

### **Dicas para escrever testes**

Ao escrever testes para sua aplicação Java Spring Boot, você deve seguir as seguintes dicas:

* **Comece cedo**: Comece a escrever testes assim que você começar a desenvolver sua aplicação. Isso tornará mais fácil escrever testes para código existente.
* **Teste tudo**: Teste todas as partes de sua aplicação, incluindo código de negócios, código de apresentação e código de infraestrutura.
* **Faça testes automatizados**: Os testes automatizados são a melhor maneira de garantir que sua aplicação esteja funcionando corretamente.

## **2. Testes Automatizados**

Testes automatizados são uma forma eficaz de garantir a qualidade do software. Eles são executados por um computador, o que os torna mais rápidos e eficientes do que os testes manuais.

### **Importância dos Testes Automatizados**

Os testes automatizados são importantes por vários motivos:

* **Garantir a qualidade**: Os testes automatizados ajudam a garantir que o software funcione conforme esperado. Eles identificam erros e problemas que podem causar uma má experiência do usuário ou até mesmo falhas do sistema.
* **Avaliar o design**: Os testes automatizados também podem ser usados para avaliar a qualidade do design de software. Eles ajudam a identificar problemas de design que podem levar a erros ou problemas de desempenho.
* **Evitar erros**: Os testes automatizados ajudam a evitar erros no software. Eles podem identificar erros antes que eles cheguem aos usuários, o que pode economizar tempo e dinheiro.

### **Vantagens do Testes Automatizados**

Os testes automatizados oferecem as seguintes vantagens:

* **Mais rápidos**: Os testes automatizados podem ser executados rapidamente, o que permite testar o software com mais frequência.
* **Mais eficientes**: Os testes automatizados não requerem a intervenção humana, o que os torna mais eficientes do que os testes manuais.
* **Mais confiáveis**: Os testes automatizados são executados da mesma forma todas as vezes, o que os torna mais confiáveis do que os testes manuais.

### **Como escrever Testes Automatizados**

* Para escrever testes automatizados em Java Spring Boot, você pode usar a biblioteca JUnit. A JUnit é uma biblioteca de testes de código aberto que é amplamente usada em Java.
* Para escrever um teste unitário, você deve criar uma classe de teste que herda de JUnit5. Em seguida, você pode escrever métodos de teste que começam com a palavra-chave `@Test`.
* Por exemplo, o seguinte código mostra um teste unitário simples que verifica se o método `add()` de uma classe `Calculator` está funcionando corretamente:

```java
public class CalculatorTest {

    @Test
    public void testAdd() {
        Calculator calculator = new Calculator();
        int expected = 5;
        int actual = calculator.add(2, 3);

        assertEquals(expected, actual);
    }
}
```

* Para escrever um teste de integração, você pode usar a biblioteca Spring Boot Test. A Spring Boot Test fornece uma variedade de recursos que facilitam a escrita de testes de integração.
* Por exemplo, o seguinte código mostra um teste de integração que verifica se um endpoint HTTP está retornando o resultado esperado:

```java
@SpringBootTest
class MyControllerTest {

    @Autowired
    private MyController controller;

    @Test
    public void testIndex() {
        ResponseEntity<String> response = controller.index();

        assertEquals(HttpStatus.OK, response.getStatusCode());
        assertEquals("Hello, world!", response.getBody());
    }
}
```

### **Dicas para escrever Testes Automatizados**

Ao escrever testes automatizados para sua aplicação Java Spring Boot, você deve seguir as seguintes dicas:

* **Comece cedo**: Comece a escrever testes assim que você começar a desenvolver sua aplicação. Isso tornará mais fácil escrever testes para código existente.
* **Teste tudo**: Teste todas as partes de sua aplicação, incluindo código de negócios, código de apresentação e código de infraestrutura.
* **Faça testes automatizados**: Os testes automatizados são a melhor maneira de garantir que sua aplicação esteja funcionando corretamente.

