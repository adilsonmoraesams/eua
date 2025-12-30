# Dia 16: Clean Architecture - A Camada Application (Use Cases)

Se o Domínio é o "o que", a Application é o "como". Hoje vamos aprender como orquestrar as regras de negócio para entregar valor ao usuário.

---

## 1. O que são Casos de Uso (Use Cases)?

Um caso de uso representa uma ação que o usuário quer realizar.

- "Cadastrar Produto"
- "Processar Pagamento"
- "Gerar Relatório de Vendas"

A camada Application recebe os dados (DTOs), chama o Domínio para validar e executar a regra, e salva o resultado através dos Repositórios (Interfaces).

---

## 2. DTOs (Data Transfer Objects) e Mapeamento

Sua API nunca deve expor a Entidade de Domínio diretamente ao mundo.

1. Use **DTOs** para receber e enviar dados.
2. Use ferramentas como **AutoMapper** ou mapeadores manuais para converter DTO -> Entidade e vice-versa.

### Por que?

Segurança e flexibilidade. Você pode mudar a Entidade interna sem quebrar o contrato da API externa.

---

## 3. Orquestração com MediatR

Como vimos brevemente no Mês 1, o MediatR brilha aqui. Cada Use Case pode ser um `Handler` independente na camada Application.

---

## 4. Lab: Implementando um Caso de Uso

1. Crie um `CreateProductRequest` (DTO).
2. Crie um serviço `ProductAppService`.
3. No método `Create`, injete o `IProductRepository` (interface definida no Domínio).
4. **Desafio**: Implemente a lógica:
   - Mapear DTO -> Entidade.
   - Chamar o método da entidade para validar o preço.
   - Salvar no repositório.

---

---

## 5. Glossário Sênior

- **Port**: Uma interface que define como dados entram ou saem (ex: `IRepository`).
- **Adapter**: A implementação real (ex: `SqlRepository`).

---

## 6. Microsoft Academy / Learn (Oficial)

- [🎓 The Application Layer (Microservices)](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/ddd-oriented-microservice#the-application-layer)
- [🎓 DTOs and Data Transfer](https://learn.microsoft.com/en-us/aspnet/core/web-api/action-return-types)
- [🎓 Clean Architecture Documentation](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures#clean-architecture)

---

_Status: [ ] Concluído_
