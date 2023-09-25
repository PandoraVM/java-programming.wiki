**Anotações de validação no Java Spring Boot**

Anotações de validação são usadas para garantir que os dados recebidos em um formulário ou requisição HTTP sejam válidos e consistentes. Elas são uma ferramenta importante para evitar erros e problemas no seu aplicativo.

**@NotNull**

A anotação `@NotNull` indica que o valor do campo não pode ser nulo. Se o valor for nulo, um erro de validação será gerado.

**Exemplo:**

```java
@NotNull
private String nome;
```

**@NotEmpty**

A anotação `@NotEmpty` indica que o valor do campo não pode ser vazio. Se o valor for vazio, um erro de validação será gerado.

**Exemplo:**

```java
@NotEmpty
private String email;
```

**@NotBlank**

A anotação `@NotBlank` é semelhante à `@NotEmpty`, mas ela permite que o valor do campo seja uma string vazia. Se o valor do campo for apenas espaços em branco, um erro de validação será gerado.

**Exemplo:**

```java
@NotBlank
private String senha;
```

**Diferença entre @NotEmpty e @NotBlank**

A diferença entre `@NotEmpty` e `@NotBlank` é que `@NotEmpty` permite que o valor do campo seja uma string vazia, enquanto `@NotBlank` não permite.

**Exemplo de código:**

```java
@RestController
public class UsuarioController {

    private final UsuarioRepository usuarioRepository;

    public UsuarioController(UsuarioRepository usuarioRepository) {
        this.usuarioRepository = usuarioRepository;
    }

    @PostMapping("/usuarios/novo")
    public Usuario criarUsuario(@RequestBody Usuario usuario) {

        // Valida os dados do usuário
        if (usuario.getNome() == null) {
            throw new RuntimeException("O nome do usuário não pode ser nulo");
        }
        if (usuario.getEmail() == null || usuario.getEmail().isEmpty()) {
            throw new RuntimeException("O e-mail do usuário não pode ser vazio");
        }
        if (usuario.getSenha() == null || usuario.getSenha().trim().isEmpty()) {
            throw new RuntimeException("A senha do usuário não pode ser vazia");
        }

        // Salva o usuário no banco de dados
        return usuarioRepository.save(usuario);
    }

}
```

O código acima usa as anotações `@NotNull`, `@NotEmpty` e `@NotBlank` para validar os dados do usuário antes de salvá-los no banco de dados.

**Conclusão**

As anotações de validação `@NotNull`, `@NotEmpty` e `@NotBlank` são ferramentas úteis para validar os dados recebidos em um formulário ou requisição HTTP. Elas ajudam a garantir que os dados sejam válidos e consistentes, o que pode evitar erros e problemas no seu aplicativo.

---

**Outras anotações de validação**

**@Size**

A anotação `@Size` é usada para validar o tamanho de uma coleção, matriz ou string. Ela pode ser usada para validar se o tamanho do campo é maior, menor ou igual a um valor específico.

**Exemplo:**

```java
@Size(min = 5, max = 100)
private String nome;
```

Este código valida que o tamanho do campo `nome` seja maior ou igual a 5 caracteres e menor ou igual a 100 caracteres.

**@Min e @Max**

As anotações `@Min` e `@Max` são usadas para validar o valor mínimo e máximo de um campo numérico.

**Exemplo:**

```java
@Min(18)
@Max(65)
private int idade;
```

Este código valida que o valor do campo `idade` seja maior ou igual a 18 anos e menor ou igual a 65 anos.

**@Email**

A anotação `@Email` é usada para validar se um campo é um endereço de e-mail válido.

**Exemplo:**

```java
@Email
private String email;
```

Este código valida que o campo `email` seja um endereço de e-mail válido.

**@Pattern**

A anotação `@Pattern` é usada para validar se um campo corresponde a um padrão de expressão regular específico.

**Exemplo:**

```java
@Pattern(regexp = "^[0-9]{11}$")
private String cpf;
```

Este código valida que o campo `cpf` seja um CPF válido.

**@Range**

A anotação `@Range` é usada para validar se um campo numérico está dentro de um determinado intervalo.

**Exemplo:**

```java
@Range(min = 1000, max = 10000)
private double salario;
```

Este código valida que o valor do campo `salario` esteja entre 1000 e 10000 reais.

**Considerações finais**

As anotações de validação são uma ferramenta poderosa que pode ajudar a garantir a qualidade dos dados recebidos pelo seu aplicativo. Elas podem ser usadas para validar uma ampla variedade de campos, incluindo campos numéricos, strings, coleções e matrizes.

Ao usar anotações de validação, você pode ajudar a evitar erros e problemas no seu aplicativo, garantindo que os dados recebidos sejam válidos e consistentes.