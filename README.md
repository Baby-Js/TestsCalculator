# Tests Calculator — laboratório de testes unitários

Projeto acadêmico para praticar testes automatizados de uma calculadora, usando C# e NUnit.

## Tecnologias

- C# / .NET 9
- NUnit
- Microsoft.NET.Test.Sdk e Coverlet

## Organização

- `Calculator.cs`: lógica da calculadora.
- `CalculatorTests.cs`: casos de teste.
- `App.Core.csproj` e `App.Tests.csproj`: projetos de aplicação e testes.
- `LabNUnit.sln`: solução .NET.

## Execução

Instale o SDK .NET 9. O projeto de testes referencia um caminho relativo de App.Core que não corresponde à organização atual dos arquivos na raiz; revise as referências e a organização da solução antes de compilar. Após corrigir os caminhos, use `dotnet test App.Tests.csproj`.

Estado: exercício de estudo. Compilação e resultados dos testes ainda precisam de validação local.
