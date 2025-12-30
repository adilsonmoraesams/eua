# Dia 15: Clean Architecture - A Camada de Domínio (O Coração)

O maior erro de arquitetura é deixar o Banco de Dados mandar no seu negócio. Hoje vamos aprender a criar o **Domínio**, a camada mais sagrada e protegida do seu sistema.

---

## 1. O que é o Domínio?

É onde residem as regras de ouro da sua empresa.

- Se você está em um banco, a regra "Não permitir saque sem saldo" é de Domínio.
- Se você está em um ERP, a regra "Cliente inadimplente não pode comprar a prazo" é de Domínio.

### Por que deve ser puro?

O Domínio não conhece o SQL Server, não conhece o ASP.NET, não conhece o JSON. Ele é feito de **POCOs** (Plain Old CLR Objects).

---

## 2. Entidades vs Value Objects

- **Entidades**: Objetos que têm uma identidade única (ID). Mesmo que o nome mude, o ID 1 continua sendo o mesmo usuário.
- **Value Objects**: Objetos sem ID, definidos apenas pelos seus valores. Exemplo: `Endereco`, `Cpf`, `Dinheiro`. Se dois endereços têm a mesma rua e número, eles são iguais.

---

## 3. Interfaces de Abstração

No Domínio, definimos as interfaces que o resto do sistema deve seguir.
Exemplo: No Domínio declaramos `IUserRepository`. A implementação real (usando EF Core) ficará em outra camada, mas o Domínio dita o **contrato**.

---

## 4. Lab: Criando sua primeira Entidade Rica

1. Crie uma classe `Product`.
2. Em vez de deixar as propriedades `public set;`, torne-as `private set;`.
3. Crie um método `UpdatePrice(decimal newPrice)` que valide se o preço é positivo antes de alterar.
4. **Desafio**: Implemente um Value Object `Cpf` que valida o formato no construtor. Se o CPF for inválido, o objeto nem sequer deve ser criado (fail-fast).

---

---

## 5. Microsoft Academy / Learn (Oficial)

- [🎓 Common application architectures](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)
- [🎓 DDD Microservices patterns](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/ddd-oriented-microservice)
- [🎓 Implementing entities and value objects](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model)

---

_Status: [ ] Concluído_
