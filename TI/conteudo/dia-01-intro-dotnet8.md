# Dia 1: A Engenharia por trás do .NET 8 - Além da Instalação

Bem-vindo ao nível sênior. Hoje não vamos apenas instalar o .NET; vamos entender como essa máquina de execução funciona. Se você quer trabalhar nos EUA, precisa saber explicar o que acontece quando você aperta "Play" no seu código.

---

## 1. A Evolução: Por que .NET 8?

O ecossistema .NET passou por três fases cruciais:

1. **.NET Framework (2002-2019)**: Apenas Windows, pesado, acoplado ao SO.
2. **.NET Core (2016-2020)**: Renascimento. Multi-plataforma, código aberto, modular.
3. **.NET 5/6/7/8 (O ".NET Unificado")**: A fusão. Uma única plataforma para Web, Mobile, Desktop, Cloud e IA.

> [!IMPORTANT]
> O .NET 8 é uma versão **LTS (Long Term Support)**, o que significa que as empresas americanas preferem usá-la em produção pela garantia de suporte por 3 anos.

---

## 2. A Arquitetura: SDK vs Runtime

- **SDK (Software Development Kit)**: O conjunto de ferramentas que você (desenvolvedor) usa para compilar, testar e criar pacotes. Inclui a CLI (Command Line Interface).
- **Runtime (CLR - Common Language Runtime)**: O "motor" que roda no servidor do cliente. Ele é responsável por gerenciar memória (Garbage Collector), segurança e execução.

---

## 3. O Fluxo de Execução: De C# a Código de Máquina

O C# não é compilado diretamente para código que o processador entende. Ele passa por um processo em duas etapas:

1. **Compilação Estática (C# -> IL)**: Quando você dá `dotnet build`, o compilador C# (Roslyn) transforma seu código em **IL (Intermediate Language)** ou MSIL. Isso é o que fica dentro das suas DLLs.
2. **Compilação Dinâmica (IL -> Native)**: Quando o app roda, a **CLR** usa o **JIT (Just-In-Time Compiler)** para transformar o IL em código de máquina específico para o processador (x64, ARM, etc).

### A Revolução: Native AOT (Ahead-Of-Time)

No .NET 8, você pode pular o JIT! O código é compilado diretamente para binário nativo antes de rodar.

- **Vantagem**: Início instantâneo e uso de memória drasticamente menor.
- **Cenário**: Ideal para AWS Lambda, Azure Functions e Microserviços ultra-leves.

---

## 4. O Sistema de Tipos Comum (CTS) e Especificação (CLS)

O .NET permite que você use C#, F# ou VB.NET e todos se comuniquem perfeitamente. Isso acontece porque todos seguem o **Common Type System**, garantindo que um `int` no C# seja o mesmo que um `Integer` no VB.NET.

---

## 5. Lab Avançado: Explorando os Binários

1. Crie um console app: `dotnet new console -n DeepDive1`.
2. Compile: `dotnet build`.
3. Vá até a pasta `bin/Debug/net8.0/`.
4. Viu o arquivo `.dll`? Ele contém o **IL**.
5. **Desafio**: Tente usar uma ferramenta como o [ILSpy](https://github.com/icsharpcode/ILSpy) para abrir essa DLL e ver como o C# "se parece" por dentro depois de compilado.

---

## 6. Glossário para Entrevistas (Ultra-Detail)

- **Managed Code**: Código que roda dentro da CLR com gestão automática de memória.
- **Unmanaged Code**: Código que roda fora (C++, APIs do Windows), onde você cuida da memória.
- **Garbage Collector (GC)**: O processo automático que limpa objetos que não estão mais sendo usados da memória RAM (Heap).
- **Bcl (Base Class Library)**: O conjunto gigante de bibliotecas padrão (System.IO, System.Linq, etc).

---

---

## 7. Referências Técnicas

- [📘 .NET Architectural Guide (Microsoft)](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/)
- [📗 Pro C# 10 with .NET 6 (Andrew Troelsen) - A bíblia do setor](https://www.google.com/search?q=Pro+C%23+10+with+.NET+6)
- [📙 Understanding JIT vs AOT](https://learn.microsoft.com/en-us/dotnet/core/deploying/native-aot/)

---

## 8. Microsoft Academy / Learn (Oficial)

- [🎓 Get started with .NET](https://learn.microsoft.com/en-us/dotnet/core/get-started)
- [🎓 .NET training on Microsoft Learn](https://learn.microsoft.com/en-us/training/dotnet/)
- [🎓 Build web APIs with ASP.NET Core](https://learn.microsoft.com/en-us/training/modules/build-web-api-aspnet-core/)

---

_Status do dia: [ ] Concluído_
