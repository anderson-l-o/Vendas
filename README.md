# IATecVenda

API REST desenvolvida em ASP.NET Core para registro e acompanhamento de vendas.

## Funcionalidades

- Registrar uma venda com vendedor e itens
- Consultar uma venda pelo identificador
- Atualizar o status da venda seguindo transições permitidas
- Visualizar os endpoints pela interface Swagger em ambiente de desenvolvimento

## Tecnologias

- .NET 9
- ASP.NET Core Web API
- Swagger/OpenAPI com Swashbuckle
- xUnit
- Moq

## Estrutura do projeto

```text
IATecVenda/
├── Controllers/       Endpoints da API
├── Enums/             Estados possíveis de uma venda
├── Interface/         Contrato do serviço de vendas
├── Models/            Venda, vendedor e item
├── Properties/        Configuração de inicialização
└── Services/          Regras de registro e alteração de status

IATecVenda.Tests/
└── VendaTest.cs       Testes dos endpoints do controller
```

## Pré-requisitos

- .NET SDK 9.0

## Como executar

Na raiz do projeto, execute:

```powershell
dotnet restore
dotnet run --project IATecVenda/IATecVenda.csproj
```

Por padrão, o projeto pode ser acessado em:

- HTTP: `http://localhost:5218`
- HTTPS: `https://localhost:7119`

Em ambiente de desenvolvimento, a interface Swagger fica disponível na raiz da aplicação:

- `http://localhost:5218`

## Endpoints

### Registrar venda

```http
POST /api/iatecvenda
Content-Type: application/json
```

Exemplo de corpo:

```json
{
  "vendedor": {
    "id": 1,
    "nome": "Carlos",
    "cpf": "12345678910"
  },
  "itens": [
    {
      "id": 1,
      "descricao": "Produto 1",
      "preco": 100,
      "quantidade": 1
    }
  ]
}
```

A venda é criada com status `AguardandoPagamento` e a data de venda é preenchida pelo serviço.

| Resposta | Situação |
|---|---|
| `201 Created` | Venda registrada |
| `400 Bad Request` | Nenhum item foi informado |

### Buscar venda

```http
GET /api/iatecvenda/{id}
```

| Resposta | Situação |
|---|---|
| `200 OK` | Venda encontrada |
| `404 Not Found` | Venda não encontrada |

### Atualizar status

```http
PATCH /api/iatecvenda/{id}/status
Content-Type: application/json
```

O corpo deve conter o valor numérico do novo status:

```json
2
```

## Status da venda

| Valor | Status |
|---:|---|
| `0` | AguardandoPagamento |
| `1` | PagamentoAprovado |
| `2` | Enviado |
| `3` | Entregue |
| `4` | Cancelado |

## Transições permitidas

- `AguardandoPagamento` -> `PagamentoAprovado`
- `AguardandoPagamento` -> `Cancelado`
- `PagamentoAprovado` -> `Enviado`
- `PagamentoAprovado` -> `Cancelado`
- `Enviado` -> `Entregue`

Qualquer transição fora dessa lista, ou um identificador inexistente, retorna `400 Bad Request`.

## Testes

Os testes podem ser executados com:

```powershell
dotnet test IATecVenda.Tests/IATecVenda.Tests.csproj
```

## Persistência

As vendas são armazenadas em uma lista estática dentro de `VendaService`. Os dados permanecem disponíveis enquanto a aplicação estiver em execução e são perdidos ao reiniciar o processo.
