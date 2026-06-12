# Marketplace API

Sistema de marketplace desenvolvido com **Java** e **Spring Boot**, inspirado em plataformas de e-commerce de grande escala. O projeto contempla o ciclo completo de compra, incluindo cadastro de produtos, controle de estoque, processamento de pagamentos, expedição e entrega.

## Objetivo

Demonstrar a construção de uma aplicação distribuída baseada em microsserviços, utilizando comunicação síncrona e assíncrona através do **Apache Kafka**.

---

## Funcionalidades

### Produtos
- Cadastro de produtos
- Consulta de produtos
- Atualização de informações
- Exclusão lógica
- Pesquisa por nome e categoria

### Estoque
- Controle de quantidade disponível
- Reserva de estoque durante a compra
- Confirmação da baixa após aprovação do pagamento
- Devolução automática em caso de falha

### Pagamentos
- Processamento de pagamentos
- Aprovação e rejeição simuladas
- Registro do histórico de transações
- Publicação de eventos de pagamento

### Envio
- Geração automática da remessa
- Criação do código de rastreamento
- Atualização do status logístico

### Entrega
- Atualização do status da entrega
- Consulta do rastreamento
- Confirmação da entrega ao cliente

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

1. Cliente realiza a compra
2. Product Service valida o produto
3. Inventory Service reserva o estoque
4. Payment Service processa o pagamento
5. Kafka publica o evento de pagamento aprovado
6. Shipping Service gera o envio
7. Delivery Service acompanha a entrega
8. Cliente recebe o pedido concluído

---

## Tecnologias Utilizadas

### Backend

| Tecnologia | Descrição |
|---|---|
| Java 21 | Linguagem principal |
| Spring Boot 3 | Framework base |
| Spring Web | API REST |
| Spring Data JPA | Persistência |
| Spring Validation | Validação de dados |
| Spring Security | Segurança |
| Spring Actuator | Monitoramento |
| Lombok | Redução de boilerplate |
| Maven | Gerenciamento de dependências |

### Mensageria

| Tecnologia | Descrição |
|---|---|
| Apache Kafka | Broker de mensagens |
| Spring Kafka | Integração com Kafka |

### Banco de Dados

| Tecnologia | Descrição |
|---|---|
| PostgreSQL | Banco relacional |
| Flyway | Versionamento de schema |

### Observabilidade

| Tecnologia | Descrição |
|---|---|
| Micrometer | Coleta de métricas |
| Prometheus | Armazenamento de métricas |
| Grafana | Visualização de métricas |
| OpenTelemetry | Rastreamento distribuído (opcional) |

### Testes

| Tecnologia | Descrição |
|---|---|
| JUnit 5 | Framework de testes |
| Mockito | Mocks e stubs |
| Testcontainers | Testes de integração com containers |
| Spring Boot Test | Suporte a testes Spring |

---

## Estrutura dos Microsserviços

### Product Service

Responsável pelo catálogo de produtos.

#### Entidade: `Product`

| Campo | Tipo |
|---|---|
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

Responsável pelo controle de estoque.

#### Entidade: `Inventory`

| Campo | Tipo |
|---|---|
| productId | UUID |
| quantity | Integer |
| updatedAt | LocalDateTime |

#### Operações

- Reservar estoque
- Confirmar baixa
- Liberar reserva

---

### Payment Service

Responsável pelo processamento de pagamentos.

#### Entidade: `Payment`

| Campo | Tipo |
|---|---|
| id | UUID |
| orderId | UUID |
| amount | BigDecimal |
| status | String |
| processedAt | LocalDateTime |

#### Status possíveis

```
PENDING
APPROVED
REJECTED
```

---

### Shipping Service

Responsável pela expedição dos pedidos.

#### Entidade: `Shipment`

| Campo | Tipo |
|---|---|
| id | UUID |
| orderId | UUID |
| trackingCode | String |
| status | String |

#### Status possíveis

```
CREATED
IN_TRANSIT
DELIVERED
```

---

### Delivery Service

Responsável pelo acompanhamento da entrega.

#### Funcionalidades

- Atualizar rastreamento
- Consultar histórico
- Confirmar entrega

---

## Eventos Kafka

### Tópicos de Estoque

```
inventory-reserved
inventory-released
inventory-confirmed
```

### Tópicos de Pagamento

```
payment-approved
payment-rejected
```

### Tópicos de Envio

```
shipment-created
shipment-updated
```

### Tópicos de Entrega

```
delivery-completed
```

### Fluxo de Eventos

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

Cada microsserviço possui seu próprio banco de dados isolado, seguindo o padrão **Database per Service**:

```
product_db
inventory_db
payment_db
shipping_db
delivery_db
```

**Benefícios:**
- Baixo acoplamento
- Independência de deploy
- Escalabilidade horizontal
- Isolamento de falhas

---

## Estrutura do Projeto

```
marketplace-api/
│
├── pom.xml
├── README.md
├── docker-compose.yml
├── .gitignore
│
├── api-gateway/
├── product-service/
├── inventory-service/
├── payment-service/
├── shipping-service/
└── delivery-service/
```

### Estrutura interna de cada serviço

```
src/
├── main/
│   ├── java/com/empresa/marketplace/
│   │   ├── MarketplaceApplication.java
│   │   │
│   │   ├── domain/
│   │   │   ├── model/
│   │   │   ├── exception/
│   │   │   └── repository/
│   │   │
│   │   ├── application/
│   │   │   ├── usecase/
│   │   │   ├── dto/
│   │   │   ├── mapper/
│   │   │   └── gateway/
│   │   │
│   │   ├── infrastructure/
│   │   │   ├── config/
│   │   │   ├── persistence/
│   │   │   ├── kafka/
│   │   │   └── web/
│   │   │
│   │   └── shared/
│   │       ├── util/
│   │       └── constants/
│   │
│   └── resources/
│       ├── application.yml
│       ├── application-dev.yml
│       ├── application-prod.yml
│       └── db/migration/
│
└── test/
    └── java/com/empresa/marketplace/
        ├── application/
        ├── domain/
        ├── infrastructure/
        └── integration/
```

### Fluxo da aplicação

```
HTTP Request → Controller → Use Case → Domain → Repository Interface
                                                        │
                                              Repository Adapter → Database

Use Case → Gateway → Kafka Producer → Kafka Topic → Kafka Consumer → Novo Use Case
```

---

## Executando Localmente

### Pré-requisitos

- Java 21+
- Maven
- Docker e Docker Compose

### 1. Subir a infraestrutura

```bash
docker-compose up -d
```

Serviços iniciados:

- PostgreSQL
- Apache Kafka
- Zookeeper
- Kafka UI

### 2. Executar os microsserviços

```bash
mvn spring-boot:run
```

---

## Melhorias Futuras

- [ ] Implementar Saga Pattern
- [ ] Adicionar autenticação JWT
- [ ] Cache com Redis
- [ ] Circuit Breaker com Resilience4j
- [ ] Deploy com Kubernetes
- [ ] Integração contínua com GitHub Actions
- [ ] Busca com Elasticsearch
- [ ] Recomendação de produtos baseada em eventos

---

## Autor

Projeto desenvolvido para fins educacionais e demonstração de arquitetura moderna para entrevistas e estudos de **Engenharia de Software Sênior**.