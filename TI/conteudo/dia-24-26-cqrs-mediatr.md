# Dia 24-26: CQRS e MediatR - Desacoplamento de Elite

Se as suas Controllers estão começando a ficar gigantes com muita lógica e injeções de 10 serviços diferentes, você precisa de CQRS e MediatR. Este é o padrão de arquitetura mais usado em microserviços modernos nos EUA.

---

## 1. O que é CQRS? (Command Query Responsibility Segregation)

É simples: **Separe quem escreve de quem lê.**

- **Command**: Ações que mudam o estado (Create, Update, Delete). Retornam pouco ou nada.
- **Query**: Ações que apenas leem dados. Nunca alteram o banco.

**Por que?** Você pode otimizar as leituras (ex: usar Cache ou Dapper para ser rápido) sem afetar as escritas complexas.

---

## 2. O Padrão Mediator (MediatR)

O MediatR é uma biblioteca que implementa o padrão Mediator. Em vez da sua Controller chamar o `OrderService.Create()`, ela envia um "Cupom" (Command) para o MediatR, e ele descobre quem sabe resolver esse cupom (Handler).

### Resultado:

Suas Controllers ficam com apenas 1 dependência: `IMediator`.

```csharp
[HttpPost]
public async Task<IActionResult> Create(CreateOrderCommand command) {
    var id = await _mediator.Send(command);
    return Ok(id);
}
```

---

## 3. Pipeline Behaviors (O "Middleware" do MediatR)

Esta é a funcionalidade mais poderosa. Você pode criar "camadas" que rodam antes e depois de cada ação (Handler):

- **Logging**: Logar automaticamente todos os comandos que entram.
- **Validation**: Rodar o FluentValidation antes mesmo do Handler ser chamado.
- **Caching**: Se for uma Query, devolver o cache antes de ir no banco.

---

## 4. Benefícios para o Mercado Americano

- **Single Responsibility**: Cada Handler faz apenas UMA coisa. É muito fácil de testar.
- **Extensibilidade**: Adicionar uma nova funcionalidade é apenas criar uma nova classe de Command e de Handler. Você não toca no código antigo!
- **Escalabilidade**: No futuro, você pode mover Commands pesados para serem processados em filas (RabbitMQ/Azure Service Bus) de forma transparente.

---

## 5. Lab de Desacoplamento

1. Instale o pacote `MediatR`.
2. Crie um `CreateProductCommand`.
3. Crie o `CreateProductHandler` (onde ficará a lógica do EF Core).
4. Envie o comando pela Controller e observe a mágica do desacoplamento.
5. **Desafio Sênior**: Implemente um `IPipelineBehavior` para medir o tempo de execução de cada Handler.

---

## 6. Referências

- [📘 MediatR Wiki & Guide](https://github.com/jbogard/MediatR/wiki)
- [📗 CQRS Pattern - Martin Fowler](https://martinfowler.com/bliki/CQRS.html)
- [📙 CQRS with MediatR in ASP.NET Core](https://code-maze.com/cqrs-mediatr-aspnet-core/)

---

_Status: [ ] Concluído_
