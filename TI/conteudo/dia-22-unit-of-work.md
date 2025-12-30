# Dia 22: Unit of Work - Consistência e Transações

O que acontece se você cria um `Cliente`, mas na hora de criar a `Conta` dele o servidor cai? Você fica com um cliente "órfão". O Unit of Work resolve isso.

---

## 1. A Unidade de Trabalho (UoW)

O Unit of Work agrupa todos os seus repositórios e garante que o comando `SaveChanges()` do EF Core só seja chamado uma vez, ao final de toda a transação.

### O papel do UoW:

- Compartilhar o mesmo `DbContext` entre todos os repositórios.
- Centralizar o commit no banco de dados.

```csharp
public interface IUnitOfWork : IDisposable {
    IUserRepository Users { get; }
    IOrderRepository Orders { get; }
    Task<bool> CommitAsync(); // Onde a mágica do SaveChanges acontece
}
```

---

## 2. All-or-Nothing (Tudo ou Nada)

Com o UoW, se a criação da Ordem falhar após a criação do Cliente, o C# não chamará o `CommitAsync()`, e o EF Core automaticamente descartará as mudanças na memória, sem nunca tocar no HD do banco.

---

## 3. Implementação Profissional

No .NET moderno, o próprio `DbContext` já implementa os padrões Repository e UoW internamente de certa forma. No entanto, em Clean Architecture, criar sua própria interface de UoW é vital para manter a **Camada Application cega** em relação ao Entity Framework.

---

## 4. Lab de Integridade

1. Crie um serviço que usa dois repositórios diferentes.
2. Tente salvar dados em um e lançar uma exceção antes de salvar no segundo.
3. Observe se o primeiro item foi parar no banco.
4. **Desafio**: Refatore para usar o Unit of Work e garanta que o primeiro item seja "cancelado" se o segundo falhar.

---

_Status: [ ] Concluído_
