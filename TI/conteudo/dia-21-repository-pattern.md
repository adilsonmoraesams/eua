# Dia 21: Repository Pattern - Abstraindo a Persistência

Hoje vamos aprender a criar uma "fachada" para seus dados. O Repository Pattern finge que seu banco de dados é apenas uma coleção gigante de objetos na memória.

---

## 1. O Problema: Acoplamento com o DbContext

Se você usa o `DbContext` direto na sua Controller ou no seu Serviço de Application:

1. Você não consegue testar sua lógica sem um banco de dados real.
2. Sua lógica de negócio fica "suja" com termos do banco (ex: `.AsNoTracking()`).
3. É impossível trocar o EF Core por outra coisa no futuro sem reescrever tudo.

---

## 2. A Solução: A Interface do Repositório

O Domínio define o que ele precisa, e a Infraestrutura entrega.

```csharp
public interface IUserRepository {
    Task<User?> GetByIdAsync(Guid id);
    Task<List<User>> GetAllActiveAsync();
    void Add(User user);
    void Remove(User user);
}
```

Observe que não há `SaveChanges()` aqui. Um repositório não deve salvar, ele deve apenas **gerenciar a coleção**.

---

## 3. Benefícios Práticos

- **Centralização**: Se você precisar adicionar um filtro de "Soft Delete" em todas as buscas de usuário, você muda em UM lugar: no Repositório.
- **Mocking**: Nos seus unit tests, você pode criar um `Mock<IUserRepository>` que retorna dados fixos instantaneamente.

---

## 4. Lab de Abstração

1. Crie uma interface `IProductRepository`.
2. Implemente-a no projeto de Infra usando `AppDbContext`.
3. **Desafio**: Implemente uma versão `InMemoryProductRepository` que usa apenas uma `List<Product>` estática. Note como a camada Application consegue usar qualquer uma das duas via DI.

---

_Status: [ ] Concluído_
