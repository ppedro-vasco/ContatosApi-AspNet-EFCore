# API de Agenda de Contatos (ASP.NET Core + Entity Framework Core)

API REST de cadastro de contatos, feita para estudar Web API em .NET: controllers, Entity Framework Core com SQL Server, migrations e Swagger.

## Tecnologias
- .NET 9 (ASP.NET Core Web API)
- Entity Framework Core 9 com SQL Server
- Swagger (Swashbuckle)

## Endpoints

| Método | Rota | O que faz |
| --- | --- | --- |
| POST | `/Contato` | Cria um contato |
| GET | `/Contato/{id}` | Busca por id |
| GET | `/Contato/ObterPorNome?nome=` | Busca por parte do nome |
| PUT | `/Contato/{id}` | Atualiza nome, telefone e situação |
| DELETE | `/Contato/{id}` | Remove |

Um contato tem `id`, `nome`, `telefone` e `ativo`.

O projeto também tem rotas de exemplo (`/Usuario/ObterDataHoraAtual`, `/Usuario/Apresentar/{nome}` e `/WeatherForecast`).

## Como rodar

Pré-requisitos: SDK do .NET 9, um SQL Server e a ferramenta `dotnet-ef`.

```bash
git clone https://github.com/ppedro-vasco/ContatosApi-AspNet-EFCore.git
cd ContatosApi-AspNet-EFCore
dotnet tool install --global dotnet-ef --version 9.*
dotnet ef database update --project ModuloAPI.csproj
dotnet run --project ModuloAPI.csproj --launch-profile http
```

Swagger: <http://localhost:5185/swagger>

A conexão padrão, em `appsettings.Development.json`, aponta para `localhost\sqlexpress` com autenticação do Windows. Para usar outro servidor, ajuste o arquivo ou defina a variável de ambiente `ConnectionStrings__ConexaoPadrao`.

## Limitações
- Sem testes automatizados, validação de entrada ou autenticação.
