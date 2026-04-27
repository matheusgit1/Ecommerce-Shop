# Ecommerce em Microsserviços com .NET 8

Este repositório implementa uma arquitetura de **microserviços** para um projeto de e-commerce, destacando práticas modernas como **Vertical Slice**, **Clean Code**, **Clean Architecture**, **CQRS**, **Event-Driven Architecture**, **gRPC** e **API Gateway**.

## Como rodar o projeto

Requisitos:

- Docker Desktop instalado
- `docker-compose` disponível
- Windows: a configuração utiliza `${APPDATA}` para montar `UserSecrets` e certificados HTTPS

Passos para iniciar o ambiente:

```bash
docker-compose -f docker-compose.yml -f docker-compose.override.yml up -d
```

Para encerrar o ambiente:

```bash
docker-compose down
```

Serviços e endereços:

- Shopping Web: `https://localhost:6065` / `http://localhost:6005`
- YARP API Gateway: `https://localhost:6064` / `http://localhost:6004`
- Catalog API: `https://localhost:6060` / `http://localhost:6000`
- Basket API: `https://localhost:6061` / `http://localhost:6001`
- Ordering API: `https://localhost:6063` / `http://localhost:6003`
- Discount gRPC: `https://localhost:6062` / `http://localhost:6002`
- RabbitMQ Management: `http://localhost:15672` (usuário: `guest`, senha: `guest`)

Banco de dados expostos:

- PostgreSQL Catalog: `localhost:5432`
- PostgreSQL Basket: `localhost:5433`
- SQL Server Ordering: `localhost:1433`

## Tecnologias principais

- .NET 8 e C# 12
- Microsserviços em ASP.NET Core
- Redis como cache distribuído
- RabbitMQ como message broker
- PostgreSQL para persistência de catálogo e carrinho
- SQL Server para Ordering
- SQLite no serviço de Discount
- gRPC para comunicação síncrona entre serviços
- YARP API Gateway para roteamento e proxy reverso
- Marten + PostgreSQL como DocumentDB/Transactional DB
- MassTransit para integração com RabbitMQ
- MediatR, FluentValidation e Mapster
- Vertical Slice Architecture
- Clean Architecture e Clean Code

## Visão geral do Docker Compose

O arquivo `docker-compose.yml` orquestra todos os serviços e dependências do projeto:

- `catalogdb`: banco de dados PostgreSQL
- `basketdb`: banco de dados PostgreSQL
- `distributedcache`: Redis
- `orderdb`: SQL Server
- `messagebroker`: RabbitMQ Management
- `catalog.api`: serviço de catálogo
- `basket.api`: serviço de carrinho
- `discount.grpc`: serviço de desconto gRPC
- `ordering.api`: serviço de pedidos
- `yarpapigateway`: gateway de API YARP
- `shopping.web`: aplicativo web de front-end

## Arquitetura e padrões

- **Microsserviços** dedicados para cada domínio: Catálogo, Carrinho, Descontos e Pedido
- **API Gateway** via YARP para unificar acesso às APIs
- **Comunicação síncrona** com gRPC e **comunicação assíncrona** com RabbitMQ
- **Cache distribuído** com Redis para melhorar desempenho do Basket
- **Banco de dados relacional** com PostgreSQL e SQL Server
- **Banco de dados leve** com SQLite no serviço de Discounts
- **Marten** para persistência de documentos no PostgreSQL
- **Clean Architecture** com separação de responsabilidades entre domínio, aplicação e infraestrutura
- **Vertical Slice** para organizar funcionalidades por recurso e reduzir acoplamento
- Boa prática de **Clean Code** em toda a solução

## Serviços implementados

### Catalog

- API minimal em ASP.NET Core
- Vertical Slice Architecture e feature folders
- CQRS com MediatR
- Validação com FluentValidation
- Document DB transacional via Marten + PostgreSQL
- Endpoints organizados com padrões de camada

### Basket

- API RESTful em ASP.NET Core
- Cache distribuído com Redis
- Consumo síncrono de serviço de desconto via gRPC
- Publicação de evento `BasketCheckout` no RabbitMQ usando MassTransit
- Uso de padrões Proxy, Decorator e Cache-Aside

### Discount

- Serviço gRPC em ASP.NET Core
- Comunicação gRPC de alta performance entre microserviços
- Protobuf para definição de mensagens e serviços
- Persistência com SQLite e Entity Framework Core

### Ordering

- Arquitetura DDD, CQRS e Clean Architecture
- Consumo de eventos RabbitMQ via MassTransit
- Persistência em SQL Server com Entity Framework Core
- Auto-migração do banco ao iniciar o serviço

### YARP API Gateway

- Reverse proxy e roteamento centralizado
- Configuração de rotas, clusters, transformações e destinos
- Suporte a rate limiting e políticas de gateway

### Shopping Web

- Aplicação web ASP.NET Core com Razor Pages
- UI que consome APIs via YARP Gateway

## Estrutura de pastas

- `ApiGateways/YarpApiGateway`: gateway YARP
- `Services/Catalog/Catalog.API`: serviço Catalog
- `Services/Basket/Basket.API`: serviço Basket
- `Services/Discount/Discount.Grpc`: serviço Discount gRPC
- `Services/Ordering/Ordering.API`: serviço Ordering
- `WebApps/Shopping.Web`: aplicação web
- `src/BuildingBlocks`: bibliotecas comuns e padrões de CQRS

## Observações

- As imagens Docker são construídas localmente a partir dos `Dockerfile` de cada serviço.
- O Redis é usado como cache distribuído para melhorar o desempenho do Basket.
- O RabbitMQ gerencia eventos assíncronos entre os serviços.
- O YARP API Gateway unifica as chamadas aos microserviços de frontend e outros consumidores.

## Autor

Este repositório é baseado no trabalho original de **Mehmet Ozkaya** e adaptado para apresentar em português as principais tecnologias e arquitetura do projeto.

