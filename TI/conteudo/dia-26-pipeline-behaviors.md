# Dia 26: Pipeline Behaviors - O Superpoder do MediatR

Imagine poder rodar um código antes e depois de **cada** ação do seu sistema, sem precisar repetir uma única linha de código. Isso são os Pipeline Behaviors.

---

## 1. O que são Behaviors?

Eles funcionam como "middlewares" específicos para suas mensagens MediatR (Commands e Queries).

### Casos de Uso Comuns:

1. **Logging**: "Iniciando comando CreateOrder...", "Finalizado em 200ms".
2. **Validation**: Rodar o FluentValidation automaticamente antes do comando chegar ao Handler.
3. **Caching**: Se for uma Query, verificar no Redis antes de ir ao banco.
4. **Resilience**: Implementar retries automáticos.

---

## 2. Implementando um Logging Behavior

Você cria uma classe que implementa `IPipelineBehavior<TRequest, TResponse>`. Nela, você recebe a requisição, chama o próximo item da fila (`next()`), e faz algo com o resultado.

```csharp
public async Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next, CancellationToken cancellationToken)
{
    _logger.LogInformation("Processing {RequestName}", typeof(TRequest).Name);
    var response = await next(); // Executa o Handler real!
    _logger.LogInformation("Finished {RequestName}", typeof(TRequest).Name);
    return response;
}
```

---

## 3. O Benefício do Desacoplamento Total

Seu Handler de `CriarPedido` agora foca **apenas** na lógica de negócio. Ele não precisa saber de logs, não precisa conferir se o objeto é nulo (a validação já barrou antes) e não precisa medir performance.

---

## 4. Lab de Pipelines

1. Crie um `ValidationBehavior` que busca todos os `IValidator<T>` injetados.
2. Se houver falhas de validação, lance uma exceção customizada.
3. **Desafio Sênior**: Crie um `PerformanceBehavior` que registra um aviso no log apenas se o comando demorar mais de 500ms para ser processado.

---

_Status: [ ] Concluído_
