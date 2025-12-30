# Dia 21-23: Repository e Unit of Work - Desacoplando o Banco

Hoje vamos falar sobre como o seu app conversa com os dados. O **Repository Pattern** é um dos padrões mais polêmicos: ele é necessário ou o EF Core já faz tudo? Para o mercado de sênior, você precisa saber os dois lados.

---

## 1. O Repositório: A Fachada de Dados

O repositório funciona como uma "coleção em memória" de objetos de negócio.

- **Benefício**: Se você quiser trocar o EF Core pelo Dapper amanhã, você só muda a implementação do Repositório. O resto do app nem percebe.
- **Testabilidade**: É fácil injetar um `MockRepository` nos seus testes unitários.

```csharp
public interface IUserRepository {
    Task<User?> GetByIdAsync(int id);
    Task AddAsync(User user);
}
```

---

## 2. Unit of Work (Unidade de Trabalho)

O **Unit of Work** garante que várias operações de repositório diferentes usem a mesma transação de banco de dados. Ele agrupa mudanças.
Se você criar um Cliente e uma Ordem, o Unit of Work garante que ou os dois são salvos, ou nenhum é.

```csharp
public interface IUnitOfWork {
    IUserRepository Users { get; }
    IOrderRepository Orders { get; }
    Task<int> CompleteAsync(); // O SaveChanges() centralizado
}
```

---

## 3. O Debate: O EF Core já é o Repositório?

Muitos arquitetos modernos dizem que o `DbSet` é o Repository e o `DbContext` é o Unit of Work.

- **Vantagem de não usar Repositórios**: Menos código, mais rápido de desenvolver, usa todo o poder do LINQ sem restrições.
- **Vantagem de usar Repositórios**: Esconde a tecnologia de banco, facilita testes e centraliza consultas SQL complexas.

> [!TIP] > **Dica de Entrevista**: Responda que "Depende da complexidade do projeto". Projetos simples podem usar o DbContext direto. Sistemas grandes e corporativos (ERPs) se beneficiam do desacoplamento dos Repositórios.

---

## 4. Repositório Genérico

Para não repetir códigos de CRUD (`Add`, `Delete`, `Id`) em toda classe, usamos Generics:

```csharp
public class GenericRepository<T> : IGenericRepository<T> where T : class {
    protected readonly AppDbContext _context;
    public GenericRepository(AppDbContext context) => _context = context;
    // ... métodos genéricos
}
```

---

## 5. Lab Avançado: Implementando o Auditor

1. Crie uma interface `IBaseRepository`.
2. Implemente o Unit of Work que recebe o `DbContext`.
3. **Desafio**: No método `Save` do seu Unit of Work, implemente uma lógica que automaticamente preenche a propriedade `CreatedAt` de qualquer entidade que herde de `BaseEntity`.

---

## 6. Referências

- [📘 Repository Pattern - Microsoft Guide](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/infrastructure-persistence-layer-design)
- [📗 Repository Pattern with EF Core (YouTube)](https://www.youtube.com/results?search_query=repository+pattern+ef+core+net+8)

---

_Status: [ ] Concluído_
