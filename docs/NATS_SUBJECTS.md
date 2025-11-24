# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-checkout-engine.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-checkout-engine.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-checkout-engine.state.mcp.create` - Criação de novo MCP
- `mcp-checkout-engine.state.mcp.update` - Atualização de MCP existente
- `mcp-checkout-engine.state.mcp.delete` - Exclusão de MCP
- `mcp-checkout-engine.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-checkout-engine.state.events.>` - Todos os eventos de estado
- `mcp-checkout-engine.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-checkout-engine.state.events.template` - Eventos relacionados a templates
- `mcp-checkout-engine.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-checkout-engine.state.cache.invalidate` - Invalidação de cache
- `mcp-checkout-engine.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-checkout-engine.mcp.generate` - Geração de projeto MCP
- `mcp-checkout-engine.mcp.validate` - Validação de projeto MCP
- `mcp-checkout-engine.mcp.deploy` - Deploy de projeto MCP
- `mcp-checkout-engine.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-checkout-engine.mcp.handlers.>` - Todos os handlers MCP
- `mcp-checkout-engine.mcp.handlers.tools` - Handlers de tools
- `mcp-checkout-engine.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-checkout-engine.ai.chat` - Requisições de chat
- `mcp-checkout-engine.ai.rag` - Operações de RAG
- `mcp-checkout-engine.ai.memory` - Operações de memória
- `mcp-checkout-engine.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-checkout-engine.ai.models.>` - Operações com modelos
- `mcp-checkout-engine.ai.models.load` - Carregamento de modelo
- `mcp-checkout-engine.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-checkout-engine.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-checkout-engine.infrastructure.storage.>` - Operações de storage
- `mcp-checkout-engine.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-checkout-engine.services.orchestration.>` - Operações de orquestração
- `mcp-checkout-engine.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-checkout-engine.monitoring.metrics.>` - Publicação de métricas
- `mcp-checkout-engine.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-checkout-engine.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-checkout-engine.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-checkout-engine.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-checkout-engine.<componente>.<evento>` ou `mcp-checkout-engine.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-checkout-engine-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-checkout-engine.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-checkout-engine.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-checkout-engine.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-checkout-engine.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

