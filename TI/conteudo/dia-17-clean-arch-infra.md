# Dia 17: Clean Architecture - Infraestrutura e a Camada Web

Hoje vamos falar das camadas que tocam o "mundo sujo" e instável: o banco de dados e a Internet. Elas são detalhes que devem ser facilmente trocáveis.

---

## 1. Camada Infrastructure (O Braço Direito)

Aqui é onde você coloca o código "pesado":

- Implementação do EF Core (`DbContext`, `Repositories`).
- Integrações com APIs externas (Stripe, Twilio).
- Serviços de Arquivo (AWS S3, Azure Blob).

**A Regra Sagrada**: A Infrastructure depende da Application para saber quais contratos executar, mas a Application nunca depende da Infrastructure.

---

## 2. Camada WebAPI/Presentation

A WebAPI é apenas um **delivery mechanism** (meio de entrega).

- Deve ser o mais "burra" possível.
- Sua única função é receber o request, chamar a Application e devolver o status code correto (200, 201, 400).

---

## 3. Dependency Injection: A Cola do Sistema

Como o sistema roda se ninguém no centro conhece quem está fora?
O arquivo `Program.cs` na WebAPI funciona como o **Composition Root**. Lá você diz: "Sempre que alguém pedir `IUserRepository`, entregue o `SqlUserRepository` que está na Infra".

---

## 4. Lab de Integração Final

1. Configure o Injetor de Dependência nativo do .NET.
2. Registre seus repositórios e serviços.
3. Crie uma Controller que injeta o seu Caso de Uso (Application).
4. **Desafio**: Tente trocar a implementação do seu Repositório por um que apenas loga no console sem salvar no banco. Note que a Controller e a Application não precisaram mudar nem uma linha de código!

---

## 5. Microsoft Academy / Learn (Oficial)

- [🎓 Infrastructure persistence layer](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/multi-container-microservice-net-applications/implement-infrastructure-persistence-layer-core)
- [🎓 ASP.NET Core Web API documentation](https://learn.microsoft.com/en-us/aspnet/core/web-api/)
- [🎓 Dependency Injection guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines)

---

_Status: [ ] Concluído_
