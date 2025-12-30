# Dia 2: Domínio do Ecossistema Moderno - Ferramentas e Estrutura

Hoje vamos sair do "Next, Next, Finish" e entender como os projetos .NET são estruturados profissionalmente. No mercado americano, espera-se que você saiba manipular projetos via terminal com a mesma fluidez que usa o Mouse.

---

## 1. SDK-Style Projects: O Novo Padrão

Antigamente, os arquivos `.csproj` eram gigantes e impossíveis de ler. Hoje usamos o **SDK-Style**, que é conciso e focado em legibilidade:

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>
</Project>
```

### O que mudou?

- **Globbing Automático**: Você não precisa listar cada arquivo `.cs` no XML. Se o arquivo está na pasta, ele está no projeto.
- **Transitive Dependencies**: Se o pacote A depende do B, você só referencia o A e o .NET resolve o resto automaticamente.

---

## 2. A CLI como Poder de Automação

O comando `dotnet` é seu melhor amigo. Vamos além do `run` e `build`:

- `dotnet sln`: Gerencia arquivos de **Solution**. Essencial para organizar múltiplos projetos (API, Testes, Core).
- `dotnet watch`: Inicia o "Hot Reload". Você altera o código e o app se atualiza sem reiniciar o processo. Vida útil para o desenvolvedor!
- `dotnet dev-certs`: Gerencia certificados HTTPS locais para que seu navegador confie na sua API.
- `dotnet tool`: Permite instalar "mini-apps" globais (como simuladores de banco ou geradores de código).

---

## 3. MSBuild: O Motor sob o Capô

Tudo o que a CLI faz, na verdade quem executa é o **MSBuild**. Ele é o motor de compilação que lê o XML e decide a ordem do que deve ser feito.

- **Target**: Uma etapa do processo (ex: Compilar, Copiar arquivos).
- **Task**: A ação específica dentro da etapa.

---

## 4. Workloads: .NET Sob Medida

O .NET é gigante (Mobile, Web, Desktop). Para economizar espaço, o .NET 8 usa **Workloads**. Você só instala o que precisa:

- `dotnet workload install aspnetcore`
- `dotnet workload install maui` (Para apps mobile)

---

## 5. Lab Avançado: Orquestrando uma Solution

1. No terminal, crie uma pasta `StudyApp`.
2. Crie uma Solution: `dotnet new sln`.
3. Crie uma WebAPI: `dotnet new webapi -n StudyApp.Api`.
4. Crie um projeto de Testes: `dotnet new xunit -n StudyApp.Tests`.
5. Adicione-os à Solution:
   ```powershell
   dotnet sln add StudyApp.Api
   dotnet sln add StudyApp.Tests
   ```
6. Referencie a API nos Testes: `dotnet add StudyApp.Tests reference StudyApp.Api`.
7. **Desafio**: Use o `dotnet watch` na pasta da API e adicione uma nova rota. Veja o terminal reagindo instantaneamente.

---

## 6. Glossário para Entrevistas (Ultra-Detail)

- **NuGet**: O gerenciador de pacotes oficial. É o "NPM" do .NET.
- **Target Framework Moniker (TFM)**: O nome curto para a versão do .NET (ex: `net8.0`).
- **Assembly**: O resultado da compilação (geralmente um `.exe` ou `.dll`).
- **GAC (Global Assembly Cache)**: O cemitério do .NET Framework onde ficavam as DLLs compartilhadas (Não existe mais no .NET Moderno!).

---

---

## 7. Referências Técnicas

- [📘 MSBuild Concepts (Microsoft)](https://learn.microsoft.com/en-us/visualstudio/msbuild/msbuild-concepts)
- [📗 NuGet Package Management Best Practices](https://learn.microsoft.com/en-us/nuget/consume-packages/overview-and-workflow)
- [📙 .NET CLI Reference](https://learn.microsoft.com/en-us/dotnet/core/tools/)

---

## 8. Microsoft Academy / Learn (Oficial)

- [🎓 .NET Core Fundamentals](https://learn.microsoft.com/en-us/dotnet/core/basics)
- [🎓 What's new in .NET 8](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-8)
- [🎓 .NET SDK overview](https://learn.microsoft.com/en-us/dotnet/core/sdk)

---

_Status do dia: [ ] Concluído_
