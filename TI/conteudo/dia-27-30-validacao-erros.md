# Dia 27-30: Validação Pro e Error Handling Global

Para fechar o seu primeiro mês com chave de ouro, vamos garantir que sua aplicação seja resiliente a erros e que a entrada de dados seja impecável. O foco aqui é **Experiência do Desenvolvedor (DX)** e **Padronização de API**.

---

## 1. FluentValidation: Regras como Código

Esqueça os atributos `[Required]` no modelo. O FluentValidation permite criar regras complexas, condicionais e reutilizáveis de forma fluida.

```csharp
public class OrderValidator : AbstractValidator<OrderRequest> {
    public OrderValidator() {
        RuleFor(x => x.Quantity).GreaterThan(0).WithMessage("Peça pelo menos 1 item.");
        RuleFor(x => x.Email).EmailAddress();
        RuleFor(x => x.Total).GreaterThan(100).When(x => x.IsPriority);
    }
}
```

---

## 2. Global Exception Handling (.NET 8 Style)

Não use `try/catch` em cada método da Controller. Centralize tudo. O .NET 8 trouxe a interface `IExceptionHandler`, que é mais performática e organizada que os middlewares antigos.

### Por que centralizar?

- **Logs Padronizados**: Você garante que todo erro seja logado no mesmo formato.
- **Segurança**: Você nunca vaza o StackTrace completo para o cliente em produção.
- **Responses Limpas**: O cliente sempre recebe um JSON padrão (`ProblemDetails`).

---

## 3. Notificações de Domínio vs Exceptions

Uma exceção custa caro para o processador. Se o usuário errou a senha, isso não é uma "exceção" do sistema, é um fluxo esperado.

- **Exception**: Para erros inesperados (Banco caiu, Disco cheio).
- **Result Pattern / Domain Notifications**: Para erros de negócio (Saldo insuficiente, Produto sem estoque).

---

## 4. O Checklist de uma API "Produção-Ready"

Se você fizer isso em um teste técnico para uma empresa americana, você ganha a vaga:

1. [ ] Respostas de erro seguem o padrão **RFC 7807**.
2. [ ] Validações rodam automaticamente via Pipeline (MediatR/Filters).
3. [ ] Existe um log detalhado de cada erro (com Correlation ID).
4. [ ] O código de negócio não tem blocos de `try/catch` poluindo a lógica.

---

## 5. Lab de Resiliência Final

1. Configure um `IExceptionHandler` global.
2. Integre o FluentValidation com o MediatR através de um `IPipelineBehavior`.
3. **Desafio**: Crie um middleware de "Correlation ID" que gera um ID único para cada request e inclua esse ID em todos os logs de erro gerados durante aquela request.

---

## 6. Referências

- [📘 FluentValidation Official Docs](https://docs.fluentvalidation.net/)
- [📗 Handle errors in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/error-handling)
- [📙 Problem Details in .NET 8](https://devblogs.microsoft.com/dotnet/asp-net-core-updates-in-dotnet-8-rc-1/#problem-details)

---

_Status: [ ] Concluído_
