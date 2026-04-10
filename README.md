# Minimal API de Registro de Veiculos com JWT

API desenvolvida para o LAB de ASP.NET Minimal APIs, com foco em:

- cadastro e consulta de veiculos
- gerenciamento de administradores
- autenticacao e autorizacao com JWT por perfil
- documentacao interativa com Swagger
- testes automatizados para garantir robustez

## Tecnologias

- .NET 8
- ASP.NET Core Minimal APIs
- Entity Framework Core
- JWT Bearer Authentication
- Swagger (Swashbuckle)
- MSTest

## Estrutura do Projeto

- Api: aplicacao principal (endpoints, autenticacao, servicos, infraestrutura)
- Test: testes unitarios e de requisicao

## Pre-requisitos

- SDK .NET 8 instalado

## Como Executar

1. Restaurar pacotes:

```bash
dotnet restore minimal-api.sln
```

2. Compilar:

```bash
dotnet build minimal-api.sln
```

3. Executar API:

```bash
dotnet run --project Api/mininal-api.csproj --launch-profile http
```

API local:

- http://localhost:5004

Swagger:

- http://localhost:5004/swagger

## Banco de Dados (Importante)

No ambiente Development, o projeto esta configurado para usar banco em memoria automaticamente.

- isso permite rodar o LAB sem precisar de MySQL local
- um administrador padrao e criado na inicializacao, se nao existir

Administrador padrao para login:

- email: administrador@teste.com
- senha: 123456

Se quiser usar MySQL, configure UseInMemoryDatabase como false e ajuste a connection string em Api/appsettings.json.

## Fluxo Rapido de Teste Manual

1. Login para gerar JWT:

```http
POST /administradores/login
Content-Type: application/json

{
  "email": "administrador@teste.com",
  "senha": "123456"
}
```

2. Copiar o token retornado.

3. No Swagger, clicar em Authorize e informar:

```text
Bearer SEU_TOKEN
```

4. Testar endpoints protegidos, por exemplo:

- GET /administradores
- GET /veiculos
- POST /veiculos

## Executar Testes

```bash
dotnet test minimal-api.sln
```

Resultado esperado atual:

- total: 4
- passando: 4
- falhando: 0

## Perfis de Acesso

- Adm: acesso completo aos endpoints administrativos e de gestao
- Editor: acesso a operacoes permitidas em veiculos

## Observacoes

- O projeto usa Startup.cs com mapeamento de endpoints Minimal API via UseEndpoints.
- A documentacao Swagger ja esta configurada com esquema Bearer JWT.

## Sugestao para GitHub

Nome do repositorio:

- minimal-api-veiculos-jwt-lab

Descricao curta:

- API de registro de veiculos com ASP.NET Minimal APIs, autenticacao JWT por perfil, Swagger e testes automatizados.

Topics (tags) sugeridas:

- aspnetcore
- dotnet
- minimal-api
- jwt
- swagger
- entity-framework-core
- mstest
- rest-api
