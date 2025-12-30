# Dia 27: FluentValidation - O Fim dos Dados Sujos (Parte 1)

Validar dados é a primeira linha de defesa do seu software. Hoje vamos aprender a usar o FluentValidation para criar regras elegantes e fáceis de ler.

---

## 1. Por que não Data Annotations?

Atributos como `[Required]` ou `[EmailAddress]` poluem suas classes e são difíceis de testar. O FluentValidation mantém as regras em classes separadas, mantendo seus DTOs limpos.

---

## 2. Sintaxe Fluida e Intuitiva

```csharp
public class UserValidator : AbstractValidator<UserDto> {
    public UserValidator() {
        RuleFor(x => x.Name)
            .NotEmpty().WithMessage("Nome é obrigatório")
            .Length(3, 50).WithMessage("Nome deve ter entre 3 e 50 caracteres");

        RuleFor(x => x.Email)
            .EmailAddress().WithMessage("E-mail inválido");
    }
}
```

---

## 3. Configurando no Injetor de Dependência

Basta uma linha no `Program.cs` para que o .NET descubra todos os seus validadores automaticamente:
`builder.Services.AddValidatorsFromAssemblyContaining<IApplicationMarker>();`

---

## 4. Lab: Sua primeira Defesa

1. Crie um DTO `RegisterUserRequest`.
2. Crie a classe `RegisterUserValidator`.
3. Adicione regras para Senha (mínimo de caracteres e números).
4. **Desafio**: Use o método `.Matches()` para validar um campo de telefone usando uma expressão regular (Regex).

---

_Status: [ ] Concluído_
