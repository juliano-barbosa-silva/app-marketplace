# Marketplace API

Sistema de marketplace desenvolvido com **Java e Spring Boot**, inspirado em plataformas de e-commerce de grande escala. O projeto contempla o ciclo completo de compra, incluindo cadastro de produtos, controle de estoque, processamento de pagamentos, expedição e entrega.

## Objetivo

Demonstrar a construção de uma aplicação distribuída baseada em microsserviços, utilizando comunicação síncrona e assíncrona através do Apache Kafka.

---

## Funcionalidades

### Produtos
- Cadastro de produtos;
- Consulta de produtos;
- Atualização de informações;
- Exclusão lógica;
- Pesquisa por nome e categoria.

### Estoque
- Controle de quantidade disponível;
- Reserva de estoque durante a compra;
- Confirmação da baixa após aprovação do pagamento;
- Devolução automática em caso de falha.

### Pagamentos
- Processamento de pagamentos;
- Aprovação e rejeição simuladas;
- Registro do histórico de transações;
- Publicação de eventos de pagamento.

### Envio
- Geração automática da remessa;
- Criação do código de rastreamento;
- Atualização do status logístico.

### Entrega
- Atualização do status da entrega;
- Consulta do rastreamento;
- Confirmação da entrega ao cliente.

---

## Arquitetura

O sistema é dividido em microsserviços independentes:

```
Cliente
   │
   ▼
API Gateway
   │
   ├── Product Service
   ├── Inventory Service
   ├── Payment Service
   ├── Shipping Service
   └── Delivery Service
          │
          ▼
        Kafka
```

### Fluxo de Compra

1. Cliente realiza a compra;
2. Product Service valida o produto;
3. Inventory Service reserva o estoque;
4. Payment Service processa o pagamento;
5. Kafka publica o evento de pagamento aprovado;
6. Shipping Service gera o envio;
7. Delivery Service acompanha a entrega;
8. Cliente recebe o pedido concluído.

---

## Tecnologias Utilizadas

### Backend

- Java 21;
- Spring Boot 3;
- Spring Web;
- Spring Data JPA;
- Spring Validation;
- Spring Security;
- Spring Actuator;
- Lombok;
- Maven.

### Mensageria

- Apache Kafka;
- Spring Kafka.

### Banco de Dados

- PostgreSQL;
- Flyway para versionamento.

### Observabilidade

- Micrometer;
- Prometheus;
- Grafana;
- OpenTelemetry (opcional).

### Testes

- JUnit 5;
- Mockito;
- Testcontainers;
- Spring Boot Test.

---

## Estrutura dos Microsserviços

### Product Service

Responsável pelo catálogo.

#### Entidades

##### Product

| Campo | Tipo |
|---------|------|
| id | UUID |
| name | String |
| description | String |
| category | String |
| price | BigDecimal |
| active | Boolean |
| createdAt | LocalDateTime |

#### Endpoints

```
POST   /products
GET    /products
GET    /products/{id}
PUT    /products/{id}
DELETE /products/{id}
```

---

### Inventory Service

Responsável pelo estoque.

#### Entidades

##### Inventory

| Campo | Tipo |
|---------|------|
| productId | UUID |
| quantity | Integer |
| updatedAt | LocalDateTime |

#### Operações

- Reservar estoque;
- Confirmar baixa;
- Liberar reserva.

---

### Payment Service

Responsável pelo pagamento.

#### Entidades

##### Payment

| Campo | Tipo |
|---------|------|
| id | UUID |
| orderId | UUID |
| amount | BigDecimal |
| status | String |
| processedAt | LocalDateTime |

#### Status

```
PENDING
APPROVED
REJECTED
```

---

### Shipping Service

Responsável pela expedição.

#### Entidades

##### Shipment

| Campo | Tipo |
|---------|------|
| id | UUID |
| orderId | UUID |
| trackingCode | String |
| status | String |

#### Status

```
CREATED
IN_TRANSIT
DELIVERED
```

---

### Delivery Service

Responsável pela entrega.

#### Funcionalidades

- Atualizar rastreamento;
- Consultar histórico;
- Confirmar entrega.

---

## Eventos Kafka

### Tópicos

### Estoque

```
inventory-reserved
inventory-released
inventory-confirmed
```

### Pagamento

```
payment-approved
payment-rejected
```

### Envio

```
shipment-created
shipment-updated
```

### Entrega

```
delivery-completed
```

---

## Exemplo do Fluxo de Eventos

```
Pedido criado
      │
      ▼
Estoque reservado
      │
      ▼
Pagamento aprovado
      │
      ▼
Kafka publica payment-approved
      │
      ▼
Envio criado
      │
      ▼
Entrega realizada
```

---

## Banco de Dados

Cada microsserviço possui seu próprio banco de dados.

```
product_db
inventory_db
payment_db
shipping_db
delivery_db
```

### Benefícios

- Baixo acoplamento;
- Independência de deploy;
- Escalabilidade horizontal;
- Isolamento de falhas.

---

## Estrutura do Projeto

```
marketplace-api
├── api-gateway
├── product-service
├── inventory-service
├── payment-service
├── shipping-service
├── delivery-service
├── docker-compose.yml
└── README.md
```

---

## Executando Localmente

### Subir infraestrutura

```bash
docker-compose up -d
```

Serviços iniciados:

- PostgreSQL;
- Apache Kafka;
- Zookeeper;
- Kafka UI.

### Executar os microsserviços

```bash
mvn spring-boot:run
```

---

## Melhorias Futuras

- Implementar Saga Pattern;
- Adicionar autenticação JWT;
- Cache com Redis;
- Circuit Breaker com Resilience4j;
- Deploy com Kubernetes;
- Integração contínua utilizando GitHub Actions;
- Busca com Elasticsearch;
- Recomendação de produtos baseada em eventos.

---

## Autor

Projeto desenvolvido para fins educacionais e demonstração de arquitetura moderna para entrevistas e estudos de Engenharia de Software Sênior.

# Exemplo de arquitetura

marketplace-api/
│
├── pom.xml
├── README.md
├── docker-compose.yml
├── .gitignore
│
└── src
├── main
│   ├── java
│   │   └── com
│   │       └── empresa
│   │           └── marketplace
│   │               │
│   │               ├── MarketplaceApplication.java
│   │               │
│   │               ├── domain
│   │               │   ├── model
│   │               │   │   ├── Product.java
│   │               │   │   ├── Order.java
│   │               │   │   └── Payment.java
│   │               │   │
│   │               │   ├── exception
│   │               │   │   ├── BusinessException.java
│   │               │   │   └── EntityNotFoundException.java
│   │               │   │
│   │               │   └── repository
│   │               │       ├── ProductRepository.java
│   │               │       ├── OrderRepository.java
│   │               │       └── PaymentRepository.java
│   │               │
│   │               ├── application
│   │               │   ├── usecase
│   │               │   │   ├── product
│   │               │   │   │   ├── CreateProductUseCase.java
│   │               │   │   │   ├── FindProductUseCase.java
│   │               │   │   │   ├── UpdateProductUseCase.java
│   │               │   │   │   └── DeleteProductUseCase.java
│   │               │   │   │
│   │               │   │   └── order
│   │               │   │       ├── CreateOrderUseCase.java
│   │               │   │       └── ProcessPaymentUseCase.java
│   │               │   │
│   │               │   ├── dto
│   │               │   │   ├── ProductDTO.java
│   │               │   │   ├── OrderDTO.java
│   │               │   │   └── PaymentDTO.java
│   │               │   │
│   │               │   ├── mapper
│   │               │   │   ├── ProductMapper.java
│   │               │   │   └── OrderMapper.java
│   │               │   │
│   │               │   └── gateway
│   │               │       ├── ProductEventPublisher.java
│   │               │       └── OrderEventPublisher.java
│   │               │
│   │               ├── infrastructure
│   │               │   ├── config
│   │               │   │   ├── KafkaConfig.java
│   │               │   │   ├── DatabaseConfig.java
│   │               │   │   ├── OpenApiConfig.java
│   │               │   │   └── BeanConfig.java
│   │               │   │
│   │               │   ├── persistence
│   │               │   │   ├── entity
│   │               │   │   │   ├── ProductEntity.java
│   │               │   │   │   ├── OrderEntity.java
│   │               │   │   │   └── PaymentEntity.java
│   │               │   │   │
│   │               │   │   ├── repository
│   │               │   │   │   ├── JpaProductRepository.java
│   │               │   │   │   ├── JpaOrderRepository.java
│   │               │   │   │   └── JpaPaymentRepository.java
│   │               │   │   │
│   │               │   │   └── adapter
│   │               │   │       ├── ProductRepositoryAdapter.java
│   │               │   │       ├── OrderRepositoryAdapter.java
│   │               │   │       └── PaymentRepositoryAdapter.java
│   │               │   │
│   │               │   ├── kafka
│   │               │   │   ├── producer
│   │               │   │   │   ├── KafkaProductProducer.java
│   │               │   │   │   └── KafkaOrderProducer.java
│   │               │   │   │
│   │               │   │   ├── consumer
│   │               │   │   │   ├── PaymentConsumer.java
│   │               │   │   │   └── StockConsumer.java
│   │               │   │   │
│   │               │   │   ├── event
│   │               │   │   │   ├── ProductCreatedEvent.java
│   │               │   │   │   ├── OrderCreatedEvent.java
│   │               │   │   │   └── PaymentProcessedEvent.java
│   │               │   │   │
│   │               │   │   └── adapter
│   │               │   │       └── KafkaEventPublisherAdapter.java
│   │               │   │
│   │               │   └── web
│   │               │       ├── controller
│   │               │       │   ├── ProductController.java
│   │               │       │   ├── OrderController.java
│   │               │       │   └── PaymentController.java
│   │               │       │
│   │               │       ├── request
│   │               │       │   ├── CreateProductRequest.java
│   │               │       │   ├── CreateOrderRequest.java
│   │               │       │   └── PaymentRequest.java
│   │               │       │
│   │               │       ├── response
│   │               │       │   ├── ProductResponse.java
│   │               │       │   ├── OrderResponse.java
│   │               │       │   └── PaymentResponse.java
│   │               │       │
│   │               │       └── exception
│   │               │           └── GlobalExceptionHandler.java
│   │               │
│   │               └── shared
│   │                   ├── util
│   │                   │   ├── JsonUtils.java
│   │                   │   └── DateUtils.java
│   │                   │
│   │                   └── constants
│   │                       └── KafkaTopics.java
│   │
│   └── resources
│       ├── application.yml
│       ├── application-dev.yml
│       ├── application-prod.yml
│       └── db
│           └── migration
│               ├── V1__create_product_table.sql
│               ├── V2__create_order_table.sql
│               └── V3__create_payment_table.sql
│
└── test
└── java
└── com
└── empresa
└── marketplace
├── application
├── domain
├── infrastructure
└── integration

# Fluxo da aplicação

HTTP Request
↓
Controller
↓
Use Case
↓
Domain
↓
Repository Interface
↓
Repository Adapter
↓
MySQL

Use Case
↓
Gateway
↓
Kafka Producer
↓
Kafka Topic
↓
Kafka Consumer
↓
Novo Use Case