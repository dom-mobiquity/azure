# Azure Microservices Demo

This repository contains a microservices-based application built with .NET Core and Azure services. The application consists of several services that work together to create an e-commerce system.

## Services

### Cart Service
A shopping cart service that manages user shopping sessions and cart items.

### Catalog Service
A product catalog service that manages the available products and their details.

### Inventory Service
An inventory management service that tracks product stock levels.

### Order Service
An order processing service that handles customer orders using Azure Functions.

## Technologies Used

- .NET Core
- Azure SQL Database
- Azure Functions
- Azure Cosmos DB
- Azure Storage
- Docker

## Project Structure

```
azure/
├── cart/           # Shopping cart service
├── catalog/        # Product catalog service
├── inventory/      # Inventory management service
└── order/         # Order processing service (Azure Functions)
```

## Getting Started

1. Clone this repository
2. Set up your Azure resources (SQL Database, Cosmos DB, Storage Account)
3. Update the connection strings in each service's configuration
4. Build and run the services locally or deploy to Azure

## Development

Each service can be developed and run independently. Refer to the individual service directories for specific setup instructions.
