# Dia 10: Estabilidade de Nível Enterprise - Resiliência e Observabilidade

Parabéns por chegar ao fim dos primeiros 10 dias! Hoje vamos aprender o que faz uma aplicação sobreviver ao "campo de batalha" da produção. Vamos dominar como lidar com falhas externas e como saber o que está acontecendo dentro do seu app.

---

## 1. O Padrão de Resiliência (Polly)

Em um sistema distribuído (Microserviços), as coisas **vão** falhar. O banco de dados vai ficar lento, o serviço de e-mail vai cair por 5 segundos.
A resiliência é a capacidade da sua app de "aguentar o tranco".

### Os 4 Pilares da Resiliência:

1. **Retry (Tentar Novamente)**: "Tive um erro de rede? Tenta de novo em 100ms."
2. **Circuit Breaker (Disjuntor)**: "O serviço de pagamento caiu? Para de tentar chamá-lo para não travar nosso app, e tenta de novo daqui a 30 segundos."
3. **Timeout**: "Se a resposta não vier em 2 segundos, desiste."
4. **Hedging**: "A primeira chamada está demorando? Dispara uma segunda chamada paralela e usa a que chegar primeiro."

---

## 2. Bibliotecas de Resiliência do .NET 8

O .NET 8 introduziu o pacote `Microsoft.Extensions.Http.Resilience`. Ele permite configurar tudo isso direto no registro do `HttpClient`:

```csharp
builder.Services.AddHttpClient("MyService")
    .AddStandardResilienceHandler(); // Configura Retry, Circuit Breaker e Timouts padrão
```

---

## 3. Observabilidade: Logs, Métricas e Traces

Se você não mede, você não gerencia.

- **Structured Logging (Serilog)**: Não grave apenas texto (`Log("Erro no id 5")`). Grave objetos (`Log("Erro no {UserId}", 5)`). Isso permite que ferramentas como **Splunk** ou **ElasticSearch** façam buscas instantâneas.
- **Health Checks**: Sua app deve ter um endpoint `/health` que diz se ela está "viva" e "saudável" (se consegue conectar no banco, etc).
- **OpenTelemetry**: O padrão mundial para coletar métricas e rastrear uma requisição passando por 10 microserviços diferentes.

---

## 4. O Novo IExceptionHandler (.NET 8)

Esqueça os middlewares de Try/Catch gigantes. O .NET 8 centralizou isso:

```csharp
public class GlobalExceptionHandler : IExceptionHandler {
    public async ValueTask<bool> TryHandleAsync(
        HttpContext httpContext, Exception exception, CancellationToken cancellationToken) {
        // Logue aqui e retorne uma resposta amigável
        return true;
    }
}
```

---

## 5. Lab Avançado: A API Inquebrável

1. Crie uma Web API que chama um serviço externo simulado (que falha 50% das vezes).
2. Adicione um **Retry Policy** que tenta 3 vezes antes de desistir.
3. Adicione um **Health Check** que verifica se o arquivo do banco de dados SQLite existe no HD.
4. **Desafio**: Use o Serilog para gravar logs em formato JSON no console e veja como a estrutura muda.

---

## 6. Glossário para Entrevistas (Ultra-Detail)

- **Exponential Backoff**: Esperar cada vez mais tempo entre os retries (ex: 2s, 4s, 8s) para não estressar um serviço que já está mal.
- **Bulkhead**: Isolar recursos para que uma falha em uma parte do app não derrube o resto.
- **Telemetry CorrelationId**: Um ID único que viaja por todos os logs de uma mesma transação do usuário.

---

---

## 7. Referências Técnicas

- [📘 Polly Documentation](https://www.thepollyproject.org/)
- [📗 .NET 8 Resilience libraries](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)
- [📙 ASP.NET Core Observability](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/logging/)

---

## 8. Microsoft Academy / Learn (Oficial)

- [🎓 Resilience in .NET](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)
- [🎓 Logging and Monitoring in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/logging/)
- [🎓 Health Checks in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/health-checks)

---

_Status do dia: [ ] Concluído_
