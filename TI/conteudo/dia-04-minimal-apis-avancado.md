# Dia 4: Minimal APIs PRO - Interceptores e Resiliência

Não basta a API ser rápida; ela precisa ser segura e fácil de manter. Hoje vamos dominar os **Endpoint Filters** e entender por que eles são preferíveis aos Middlewares para lógica de negócio.

---

## 1. Middleware vs. Endpoint Filter: A Luta

| Característica | Middleware                     | Endpoint Filter                        |
| :------------- | :----------------------------- | :------------------------------------- |
| **Escopo**     | Global (Toda a aplicação)      | Específico da Rota ou Grupo            |
| **Contexto**   | HTTP Context Puro              | Possui acesso aos argumentos do método |
| **Execução**   | Início do Pipeline             | Logo antes da lógica da rota           |
| **Uso Ideal**  | Autenticação, CORS, Compressão | Validação de DTOs, Logging de Rota     |

---

## 2. A anatomia de um Filter Profissional

Um filtro pode ler os argumentos que o usuário enviou, alterá-los ou até interromper a execução (Short-circuit).

```csharp
app.MapPost("/orders", (Order order) => ...)
   .AddEndpointFilter(async (context, next) => {
       // 1. Lógica ANTES do endpoint
       var order = context.GetArgument<Order>(0);
       if (order.Amount > 1000000) return Results.BadRequest("Valor suspeito!");

       // 2. Chama o próximo filtro ou o endpoint real
       var result = await next(context);

       // 3. Lógica DEPOIS (útil para logs de auditoria)
       Console.WriteLine("Pedido processado com sucesso!");
       return result;
   });
```

---

## 3. Validação Centralizada (FluentValidation Integration)

Em vez de poluir o endpoint com `if (!result.IsValid)`, use um filtro genérico que valide qualquer objeto que use FluentValidation. Isso é o que empresas como Netflix e Microsoft fazem em seus microserviços.

```csharp
// Exemplo de Filtro de Validação de Domínio
public class ValidationFilter<T>(IValidator<T> validator) : IEndpointFilter
{
    public async ValueTask<object?> InvokeAsync(EndpointFilterInvocationContext context, EndpointFilterDelegate next)
    {
        var arg = context.GetArgument<T>(0);
        var result = await validator.ValidateAsync(arg);

        if (!result.IsValid)
            return Results.ValidationProblem(result.ToDictionary());

        return await next(context);
    }
}
```

---

## 4. Problem Details (RFC 7807) Deep Dive

O .NET 8 padronizou as respostas de erro. Se sua API falha, ela não deve retornar apenas um "500 Internal Server Error". Ela deve retornar um JSON com:

- **Type**: Link para documentação do erro.
- **Title**: Título curto.
- **Status**: Código HTTP.
- **Instance**: Onde ocorreu (URI).

```csharp
builder.Services.AddProblemDetails(options => {
    options.CustomizeProblemDetails = ctx => {
        ctx.ProblemDetails.Extensions.Add("node", Environment.MachineName);
    };
});
```

---

## 5. Lab Avançado: O Filtro de Auditoria

1. No seu projeto, crie um `EndpointFilter` que use um `Stopwatch` para medir quanto tempo a rota leva para rodar.
2. Logue o resultado no console com o nome da rota e o tempo em milissegundos.
3. **Desafio**: Tente criar um filtro que altere o resultado do endpoint (ex: se o endpoint retornar uma string, o filtro transforma em `new { Text = result }`).

---

## 6. Glossário para Entrevistas (Ultra-Detail)

- **Short-circuiting**: Quando um filtro ou middleware interrompe o fluxo e retorna uma resposta antes de chegar na lógica principal.
- **Indempotent Action**: Uma ação que pode ser repetida várias vezes sem mudar o resultado final (importante em APIs de pagamento).
- **TypedResults**: A subclasse de Results que permite testes unitários sem casting.

---

---

## 7. Referências Técnicas

- [📘 Endpoint Filters in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/minimal-apis/filters)
- [📗 Problem Details for HTTP APIs (RFC 7807)](https://datatracker.ietf.org/doc/html/rfc7807)
- [📙 FluentValidation Documentation](https://docs.fluentvalidation.net/)

---

## 8. Microsoft Academy / Learn (Oficial)

- [🎓 Minimal API filters](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/minimal-apis/min-api-filters)
- [🎓 FluentValidation documentation](https://docs.fluentvalidation.net/)
- [🎓 Problem Details in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/error-handling#problem-details)

---

_Status do dia: [ ] Concluído_
