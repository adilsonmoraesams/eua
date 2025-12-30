# Dia 23: Repositórios Genéricos vs Específicos

Você deve criar um repositório para cada entidade? Ou um único código que serve para todas? Hoje vamos discutir produtividade vs flexibilidade.

---

## 1. O Repositório Genérico

Para evitar escrever `Add`, `Update` e `Delete` em 50 arquivos diferentes, usamos Generics.

```csharp
public interface IGenericRepository<T> where T : class {
    Task<T?> GetByIdAsync(Guid id);
    void Add(T entity);
    // ...
}
```

---

## 2. O Perigo da Abstração Excessiva

Repositórios genéricos são ótimos, mas eles têm um limite. Se você precisa de uma busca complexa (ex: "Todos os usuários que compraram mais de 10 itens nos últimos 3 dias"), colocar isso em um genérico vai deixá-lo confuso.

### A Estratégia Recomendada:

1. Comece com um **Generic Repository** para o básico (CRUD).
2. Se uma entidade precisar de algo especial, crie uma interface **Específica** que herda da genérica.

```csharp
public interface IUserRepository : IGenericRepository<User> {
    Task<User?> GetByEmailWithOrdersAsync(string email); // Especialidade!
}
```

---

## 3. DRY vs Anemic Domain

Em empresas americanas, valoriza-se muito o princípio **DRY (Don't Repeat Yourself)**. Repositórios genéricos ajudam nisso, mas nunca sacrifique a clareza do código em nome da economia de linhas.

---

## 4. Lab de Produtividade

1. Implemente uma classe `GenericRepository<T>`.
2. Implemente o `UserRepository` estendendo-a.
3. **Desafio**: No repositório genérico, use o EF Core para buscar entidades de forma assíncrona recebendo um `Expression<Func<T, bool>>` como filtro.

---

_Status: [ ] Concluído_
