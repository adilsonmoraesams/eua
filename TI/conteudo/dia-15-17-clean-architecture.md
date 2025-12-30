# Dia 15-17: Clean Architecture - O Padrão das Big Techs

Se você quer trabalhar em empresas americanas como Google, Amazon ou startups de alto nível, você precisa saber organizar seu código. A **Clean Architecture** (Arquitetura Limpa) é o padrão ouro para sistemas escaláveis e testáveis.

---

## 1. O Grande Objetivo: Independência

A ideia central é que o seu **Negócio (Domain)** não deve depender de nada: nem de banco de dados, nem de interface web, nem de bibliotecas de terceiros.

### A Regra de Dependência

As dependências sempre apontam para o **centro**.

- **WebAPI** depende de **Application**
- **Infrastructure** depende de **Application**
- **Application** depende de **Domain**
- **Domain** NÃO DEPENDE DE NINGUÉM.

---

## 2. As Camadas na Prática

- **Domain**: O "Coração". Contém Entidades, Interfaces Base, Exceções de Domínio e Lógica de Negócio pura. (0 dependências externas).
- **Application**: Os "Casos de Uso". Onde ficam os DTOs, Mapeadores (AutoMapper) e Orquestração (MediatR). Ela define o que o sistema faz.
- **Infrastructure**: O "Mundo Externo". Implementação do Banco de Dados (EF Core), Envio de E-mails, Integração com APIs externas (Stripe, AWS).
- **WebAPI**: A "Porta de Entrada". Controllers, Middlewares e Configurações de Injeção de Dependência.

---

## 3. Por que usar? (The American Standard)

1. **Testabilidade Total**: Você testa a lógica de negócio sem precisar de um banco de dados real.
2. **Independência de Framework**: Se o .NET 9 mudar tudo, seu Domínio continua intacto.
3. **Escalabilidade de Equipe**: Diferentes devs podem trabalhar em camadas diferentes sem conflitos constantes.

---

## 4. O Fluxo de uma Requisição

1. **WebAPI** recebe o JSON.
2. Converte para um **DTO (Data Transfer Object)**.
3. Envia para a **Application**.
4. A **Application** busca a Entidade no **Domain**.
5. Executa a regra de negócio.
6. A **Infrastructure** salva no banco.
7. Retorna o resultado para a WebAPI.

---

## 5. Lab de Arquitetura: Criando o Esqueleto

1. Crie uma solução: `dotnet new sln -n MyProject`.
2. Crie os 4 projetos (Class Library para os 3 primeiros, Web para o último).
3. Faça as referências de projeto (`dotnet add reference`) seguindo a regra: Todos apontam para o centro.
4. **Desafio**: Tente instanciar um `DbContext` dentro do projeto `Domain`. Se você configurou certo, o Visual Studio não vai deixar!

---

## 6. Glossário para Entrevistas (Ultra-Detail)

- **Domain Entity**: Uma classe que representa um objeto de negócio com identidade (ex: Usuario, Pedido).
- **Plain Old CLR Object (POCO)**: Classes simples, sem heranças de frameworks.
- **Dependency Inversion (DIP)**: A técnica de usar interfaces no Application que são implementadas no Infrastructure.

---

## 7. Referências

- [📘 The Clean Architecture - Martin Fowler](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [📗 Jason Taylor Clean Architecture Template (Padrão de Mercado)](https://github.com/jasontaylordev/CleanArchitecture)

---

_Status: [ ] Concluído_
