# Dia 18-20: SOLID Principles - Engineering Excellence

SOLID não é teoria; é sobrevivência. Em uma entrevista técnica nos EUA, 90% das perguntas de "System Design" e "Code Review" giram em torno desses 5 princípios criados por Robert C. Martin (Uncle Bob).

---

## S - Single Responsibility (Responsabilidade Única)

> "Uma classe deve ter um, e apenas um, motivo para mudar."

- **Erro comum**: Uma classe `UserService` que valida o e-mail, salva no banco e envia o e-mail de boas-vindas.
- **Certo**: Divida em `UserValidator`, `UserRepository` e `EmailService`.

---

## O - Open/Closed (Aberto/Fechado)

> "Classes devem estar abertas para extensão, mas fechadas para modificação."

- **A ideia**: Você deve conseguir adicionar uma nova funcionalidade (ex: um novo tipo de pagamento) sem alterar o código que já existe e funciona. Use **Polimorfismo** e **Interfaces**.

---

## L - Liskov Substitution (Substituição de Liskov)

> "Uma classe filha deve poder ser substituída pela sua classe pai sem quebrar o sistema."

- **O segredo**: Se você tem uma `class Passaro` com o método `Voar()`, e sua `class Pinguim` herda de `Passaro`, mas não voa (lança uma exceção), você quebrou o Liskov.
- **Dica**: Prefira composição ou interfaces menores.

---

## I - Interface Segregation (Segregação de Interface)

> "Nenhum cliente deve ser forçado a depender de métodos que não utiliza."

- **Erro**: Criar uma interface `IMachine` com `Print()`, `Scan()` e `Fax()`. Uma impressora comum será obrigada a implementar `Scan()` e `Fax()` sem precisar.
- **Certo**: Crie `IPrinter`, `IScanner` e `IFax`.

---

## D - Dependency Inversion (Inversão de Dependência)

> "Dependa de abstrações, não de implementações."

- **Na prática**: Sua classe de negócio deve pedir um `IRepository`, não um `SqlRepository`. Isso permite que você troque o banco sem mudar a regra de negócio. (Este é o motor por trás do .NET DI Container).

---

## ⚖️ O Trade-off do SOLID

SOLID torna o código mais complexo à primeira vista (mais classes, mais arquivos). No entanto, ele torna o custo de manutenção no longo prazo muito menor. Em empresas americanas, o **custo de manutenção** é a métrica mais importante.

---

## 7. Desafio: O Refactor SOLID

1. Pegue um código antigo seu (ou peça para uma IA gerar um código "espaguete").
2. Identifique qual princípio está sendo quebrado.
3. Refatore usando Injeção de Dependência e Interfaces.
4. **Desafio Sênior**: Explique por que o Open/Closed Principle é vital para criar bibliotecas (packages NuGet).

---

## 8. Referências

- [📘 SOLID Principles for Beginners](https://en.wikipedia.org/wiki/SOLID)
- [📗 C# SOLID Principles with Examples](https://www.freecodecamp.org/news/solid-principles-explained-in-plain-english/)

---

_Status: [ ] Concluído_
