# Dia 6: Configuração Profissional - Resiliência e Monitoramento

Uma aplicação que "crasha" em produção porque faltou uma variável de ambiente é um erro de amador. Hoje vamos aprender a criar sistemas de configuração à prova de balas no .NET 8.

---

## 1. IOptions vs. IOptionsSnapshot vs. IOptionsMonitor

Esta é a pergunta de ouro em entrevistas sênior. Entenda a diferença de arquitetura:

| Interface                 | Ciclo de Vida | Atualização?      | Quando usar?                                                                                                   |
| :------------------------ | :------------ | :---------------- | :------------------------------------------------------------------------------------------------------------- |
| **`IOptions<T>`**         | Singleton     | Não               | Configurações estáticas que não mudam. É o mais rápido.                                                        |
| **`IOptionsSnapshot<T>`** | Scoped        | Sim (por request) | Quando você precisa que o valor mude durante o tempo de execução mas seja estável dentro de uma mesma request. |
| **`IOptionsMonitor<T>`**  | Singleton     | Sim (real-time)   | Configurações dinâmicas (ex: Feature Flags) que mudam sem reiniciar o app.                                     |

---

## 2. Validação "Fail-Fast" no Startup

A melhor prática é validar as configurações **no momento em que o app sobe**. Se algo estiver errado, o app nem inicia.

```csharp
builder.Services.AddOptions<SmtpSettings>()
    .Bind(builder.Configuration.GetSection("Smtp"))
    .ValidateDataAnnotations() // Usa atributos como [Required], [EmailAddress]
    .Validate(config => {
        // Validação customizada complexa
        return config.Port > 0;
    }, "A porta deve ser maior que zero.")
    .ValidateOnStart(); // CRÍTICO: Explode no boot se falhar
```

---

## 3. Configuration Providers: Além do JSON

O .NET pode ler de qualquer lugar através de Providers plugáveis. A ordem importa:

1. `InMemoryConfigurationSource`: Para testes rápidos.
2. `JsonConfigurationSource`: O padrão `appsettings.json`.
3. `EnvironmentVariablesConfigurationSource`: Para Docker/Kubernetes.
4. `AzureKeyVaultConfigurationSource`: O cofre de segredos profissional.

> [!TIP]
> Em produção (Cloud), use Variáveis de Ambiente ou Key Vault. **Nunca** use arquivos JSON para segredos reais.

---

## 4. Ocultando Segredo (User Secrets Avançado)

O `dotnet user-secrets` armazena os dados em `%APPDATA%\Microsoft\UserSecrets\<GUID>\secrets.json`.

- Ele **não** faz parte do projeto.
- Ele **não** é commitado no Git.
- O .NET o carrega apenas se `ASPNETCORE_ENVIRONMENT` for `Development`.

---

## 5. Lab Avançado: O Validador de Boot

1. Crie uma classe `AppConfig` com uma propriedade `ApiKey` que é `[Required]`.
2. Configure o `ValidateOnStart()`.
3. Tente rodar o app sem essa configuração no `appsettings.json`.
4. Observe o log de erro detalhado que o .NET gera impedindo a subida do servidor.
5. **Desafio**: Implemente um `IOptionsMonitor` e mude o JSON enquanto a app roda. Use o evento `.OnChange` para logar o novo valor no terminal.

---

## 6. Glossário para Entrevistas (Ultra-Detail)

- **Configuration Chaining**: A habilidade do .NET de "mesclar" fontes de dados.
- **Binder**: O componente que mapeia os pares chave-valor do JSON para as propriedades da sua classe C#.
- **Post-Configuration**: O método `PostConfigure` permite que você altere uma configuração _depois_ que ela foi lida e validada.

---

## 7. Referências Técnicas

- [🎓 Configuration in .NET](https://learn.microsoft.com/en-us/dotnet/core/extensions/configuration)
- [🎓 Options pattern in .NET](https://learn.microsoft.com/en-us/dotnet/core/extensions/options)
- [🎓 Safe storage of app secrets](https://learn.microsoft.com/en-us/aspnet/core/security/app-secrets)

---

_Status do dia: [ ] Concluído_
