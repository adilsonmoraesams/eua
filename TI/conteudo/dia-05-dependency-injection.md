# Dia 5: Dependency Injection (DI) - O Guia Definitivo

Dependency Injection (DI) não é apenas uma "funcionalidade do framework"; é um dos padrões de design mais importantes da engenharia de software moderna. Para o mercado americano, dominar DI é o que separa um programador júnior de um engenheiro de software.

---

## 1. O que é Injeção de Dependência?

Em termos simples, **Injeção de Dependência** é uma técnica onde um objeto recebe suas dependências de uma fonte externa, em vez de criá-las ele mesmo.

### O Problema: Acoplamento Rígido (Hard Dependency)

Sem DI, as classes são "donas" de suas dependências:

```csharp
public class OrderService {
    private readonly EmailService _emailService;

    public OrderService() {
        // PROBLEMA: OrderService está "preso" ao EmailService concreto.
        // Se quisermos testar sem enviar e-mails reais, não conseguimos.
        _emailService = new EmailService();
    }
}
```

---

## 2. O Conceito Base: IoC e DIP

Para entender DI, você precisa de dois conceitos que sempre aparecem em entrevistas:

### A. Inversão de Controle (Inversion of Control - IoC)

É o princípio genérico onde o fluxo de controle da aplicação é invertido. Em vez de você chamar o framework, o framework chama você. A DI é uma forma de aplicar IoC para a criação de objetos.

### B. Princípio de Inversão de Dependência (DIP - o 'D' do SOLID)

Este princípio diz:

1. Módulos de alto nível não devem depender de módulos de baixo nível. Ambos devem depender de **abstrações** (Interfaces).
2. Abstrações não devem depender de detalhes. Detalhes devem depender de abstrações.

---

## 3. Os Benefícios da DI

Por que gastar tempo configurando isso?

1. **Testabilidade (Unit Testing)**: Você pode "mockar" (simular) dependências. Ex: Injetar um `MockEmailService` que não envia e-mails de verdade durante os testes.
2. **Desacoplamento (Decoupling)**: O sistema fica modular. Você pode trocar o banco de dados (SQL Server para PostgreSQL) apenas mudando uma linha no `Program.cs`.
3. **Manutenibilidade**: Mudanças em uma classe não quebram outras classes em cadeia.
4. **Ciclo de Vida Gerenciado**: O .NET cuida de criar e destruir os objetos para você (limpeza de memória).

---

## 4. Implementação no .NET 8 (Lifetimes)

O .NET possui um "Container de DI" nativo. Ao registrar um serviço, você define quanto tempo ele vive:

### 1. Transient (`AddTransient`)

- **Conceito**: Criado toda vez que é solicitado.
- **Uso**: Serviços leves e sem estado. Cada classe que pedir esse serviço receberá uma instância nova e única.

### 2. Scoped (`AddScoped`)

- **Conceito**: Criado uma vez por requisição HTTP.
- **Uso**: O mais comum em Web APIs. O `DbContext` (banco de dados) é Scoped para garantir que todas as classes na mesma request usem a mesma conexão.

### 3. Singleton (`AddSingleton`)

- **Conceito**: Criado uma única vez na primeira solicitação e vive até o app desligar.
- **Uso**: Caches globais, configurações de sistema. **Atenção**: Precisa ser Thread-Safe (seguro para acesso simultâneo).

---

## 5. Exemplo Prático: Antes vs Depois

### ❌ Antes (Sem DI)

```csharp
public class ReportGenerator {
    public void Generate() {
        var printer = new LaserPrinter(); // Acoplamento forte
        printer.Print("Relatório");
    }
}
```

### ✅ Depois (Com DI)

```csharp
public interface IPrinter { void Print(string text); }

public class ReportGenerator(IPrinter printer) { // Injeção via Construtor Primário
    public void Generate() {
        printer.Print("Relatório");
    }
}

// No Program.cs (Onde a mágica acontece)
builder.Services.AddTransient<IPrinter, LaserPrinter>();
```

---

## 6. Referências de Estudo (Links Oficiais)

Para se tornar um especialista, estude estas fontes:

- 📘 [**Documentação Oficial da Microsoft - DI no .NET**](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection)
- 📗 [**Artigo Clássico de Martin Fowler sobre DI e IoC**](https://martinfowler.com/articles/injection.html)
- 📙 [**Best Practices: Guia de DI no ASP.NET Core**](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection)

---

## 7. Microsoft Academy / Learn (Oficial)

- [🎓 Dependency Injection in .NET](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection)
- [🎓 Service lifetimes](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection#service-lifetimes)
- [🎓 Dependency Injection guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines)

---

## 8. Desafio Técnico (Interview Level)

1. Crie uma interface `ITaxCalculator`.
2. Crie duas implementações: `AmericanTaxCalculator` (10%) e `BrazilianTaxCalculator` (20%).
3. Use a Injeção de Dependência para decidir qual usar no `Program.cs`.
4. **Pergunta Crítica**: O que acontece se você tentar injetar um serviço **Scoped** dentro de um **Singleton**? (Pesquise sobre "Captive Dependency").

---

_Status do dia: [ ] Concluído_
