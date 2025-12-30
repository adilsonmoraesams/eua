# Dia 8: EF Core Masterclass - Performance e Arquitetura Avançada

Consultar dados é fácil. Otimizar essas consultas para que elas suportem milhares de usuários por segundo sem degradar o banco de dados é o que define um arquiteto .NET. Hoje vamos dominar a performance extrema no EF Core.

---

## 1. Interceptors: O "Middleware" do Banco de Dados

Os interceptores permitem que você execute lógica de forma transparente toda vez que o EF vai falar com o banco. O caso de uso mais comum é a **Auditoria**.

### Exemplo: Auditor de Comandos SQL

Você pode logar toda consulta que demora mais de 1 segundo automaticamente:

```csharp
public class SlowQueryInterceptor : DbCommandInterceptor {
    public override DbDataReader ReaderExecuting(
        DbCommand command, CommandEventData eventData, DbDataReader result) {
        // Analise o SQL antes de ser executado
        return result;
    }
}
```

---

## 2. Global Query Filters (Multi-tenancy e Soft Delete)

E se você tiver um sistema onde cada cliente só pode ver seus próprios dados? Em vez de colocar `.Where(x => x.TenantId == 1)` em todo lugar, você define isso uma vez no `OnModelCreating`:

```csharp
modelBuilder.Entity<Order>().HasQueryFilter(o => o.TenantId == currentTenantId);
```

> [!TIP] > **Dica Sênior**: Isso garante que você nunca esqueça de filtrar dados sensíveis, evitando que um cliente veja dados de outro (Vulnerabilidade de segurança grave!).

---

## 3. Compiled Queries: Velocidade Máxima

Se você tem uma consulta que roda milhares de vezes (ex: buscar um produto por código de barras), o EF tem que transformar esse LINQ em SQL toda vez. Com **Compiled Queries**, você faz isso uma única vez e "guarda" o SQL pronto.

```csharp
private static readonly Func<AppDbContext, int, Task<Product?>> GetProductById =
    EF.CompileAsyncQuery((AppDbContext context, int id) =>
        context.Products.FirstOrDefault(p => p.Id == id));
```

---

## 4. Otimização de Leitura: `AsNoTracking` e `AsNoTrackingWithIdentityResolution`

- **`AsNoTracking()`**: O EF não coloca o objeto no Change Tracker. É 20-30% mais rápido. **Use sempre em leituras para telas.**
- **`AsNoTrackingWithIdentityResolution()`**: O EF não rastreia para mudanças, mas garante que se o mesmo autor aparecer em dois livros, ele use a mesma instância de memória. Ideal para gráficos de objetos complexos.

---

## 5. Lab Avançado: Otimizando o N+1

1. Crie um endpoint que busque Categorias e seus Produtos.
2. Primeiro, faça sem `Include` e veja no log do EF as dezenas de consultas geradas.
3. Adicione o `.Include()`.
4. Adicione o `.AsSplitQuery()` e veja como o SQL muda de um `JOIN` gigante para dois `SELECTs` simples.
5. **Desafio**: Use o `EF.Functions.Like` para fazer uma busca fonética ou parcial e veja como o EF traduz isso para o SQL específico do SQLite/SQL Server.

---

## 6. Glossário para Entrevistas (Ultra-Detail)

- **Execution Strategy**: A lógica de "Retry" automático quando a conexão com o banco falha momentaneamente.
- **Explicit Loading**: Usar `context.Entry(user).Collection(u => u.Orders).Load()` para carregar dados sob demanda.
- **Cartesian Explosion**: O perigo de usar muitos `Include` juntos, resultando em milhões de linhas repetidas no retorno do SQL.

---

---

## 7. Referências Técnicas

- [🎓 EF Core Interceptors](https://learn.microsoft.com/en-us/ef/core/logging-events-diagnostics/interceptors)
- [🎓 Global Query Filters](https://learn.microsoft.com/en-us/ef/core/querying/filters)
- [🎓 Compiled Queries](https://learn.microsoft.com/en-us/ef/core/querying/compiled-queries)

---

## 8. Microsoft Academy / Learn (Oficial)

- [🎓 Performance tuning with Entity Framework Core](https://learn.microsoft.com/en-us/ef/core/performance/)
- [🎓 Use EF Core to build a production-ready application](https://learn.microsoft.com/en-us/training/modules/aspnet-core-data-entity-framework-core/)
- [🎓 Handle concurrency with EF Core](https://learn.microsoft.com/en-us/ef/core/saving/concurrency)

---

_Status do dia: [ ] Concluído_
