# RheoAgens - Enterprise Internal Process Automation Platform

## Overview

RheoAgens is a comprehensive enterprise-grade AI agent platform designed specifically for internal business process automation. Built with modern technologies and enterprise security standards, it enables organizations to transform their operations through intelligent AI agents that can access, analyze, and act on internal business data.

**🚀 Now with OpenRouter Integration - Cost-Optimized AI with DeepSeek V3.1!**

## Key Features

### 🚀 Core Platform Capabilities

- **Multi-Agent Orchestration Engine**: Coordinate complex workflows across multiple AI agents
- **Industry-Specific Modules**: Pre-built solutions for E-commerce, Fintech, Supply Chain, and HR
- **Deep Enterprise Integration**: Direct access to databases, ERP systems, and internal APIs
- **Real-time Decision Making**: AI-powered autonomous decision-making with human oversight
- **Enterprise-Grade Security**: SOC 2 Type II compliance, end-to-end encryption, role-based access
- **Cost-Optimized AI**: Multi-provider support with automatic cost optimization

### 🤖 AI Provider Integration

#### OpenRouter (Primary Provider)
- **DeepSeek V3.1**: Free tier with excellent performance
- **DeepSeek Coder 33B**: Advanced coding and reasoning capabilities
- **Cost**: $0.0002 per 1K tokens (95% cost savings vs GPT-4)
- **Models**: Multiple DeepSeek variants, Claude, and other models

#### OpenAI (Fallback Provider)
- **GPT-4**: High-performance reasoning
- **GPT-4 Turbo**: Optimized for speed and cost
- **GPT-3.5 Turbo**: Cost-effective for simple tasks

#### Anthropic (Premium Provider)
- **Claude 3 Opus**: Maximum reasoning capability
- **Claude 3 Sonnet**: Balanced performance
- **Claude 3 Haiku**: Fast and cost-effective

### 🏭 Industry Modules

#### E-commerce Intelligence
- Customer segmentation & LTV prediction
- Dynamic pricing optimization
- Inventory optimization
- Demand forecasting
- Customer behavior analysis

#### Fintech Risk Engine
- Real-time fraud detection
- Adaptive risk scoring
- Compliance checking
- Transaction monitoring
- KYC verification
- Credit assessment

#### Supply Chain Optimization (Coming Soon)
- Autonomous procurement
- Inventory management
- Route optimization
- Supplier assessment

#### HR Analytics Suite (Coming Soon)
- Performance modeling
- Compensation analysis
- Talent prediction
- Recruitment optimization

## Architecture

### Technology Stack

- **Backend**: FastAPI, Python 3.9+
- **Database**: PostgreSQL with SQLAlchemy ORM
- **AI/ML**: OpenRouter (DeepSeek V3.1), OpenAI GPT-4, LangChain, CrewAI
- **Caching**: Redis
- **Task Queue**: Celery
- **Security**: JWT authentication, role-based access control
- **Monitoring**: Prometheus metrics, structured logging

### System Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   API Gateway   │    │   Load Balancer │
│   (React/Vue)   │◄──►│   (FastAPI)     │◄──►│   (Nginx)       │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                │
                                ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Agent         │    │   Workflow      │    │   Task          │
│   Orchestrator  │◄──►│   Engine        │◄──►│   Scheduler     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                │
                                ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Industry      │    │   AI Provider   │    │   Enterprise    │
│   Agents        │◄──►│   Manager       │◄──►│   Integrations  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                │
                                ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   OpenRouter    │    │   OpenAI        │    │   Anthropic     │
│   (DeepSeek)    │◄──►│   (GPT-4)       │◄──►│   (Claude)      │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## Quick Start

### Prerequisites

- Python 3.9+
- PostgreSQL 13+
- Redis 6+
- Docker (optional)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-org/rheoagens.git
   cd rheoagens
   ```

2. **Set up virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment**
   ```bash
   # Create .env file with your configuration
   cat > .env << EOF
   # Database Configuration
   DATABASE_URL=postgresql://rheoagens:password@localhost:5432/rheoagens
   REDIS_URL=redis://localhost:6379
   
   # Security Configuration
   SECRET_KEY=your-secret-key-change-this-in-production
   ACCESS_TOKEN_EXPIRE_MINUTES=30
   
   # AI/ML Configuration
   OPENAI_API_KEY=your-openai-api-key-here
   ANTHROPIC_API_KEY=your-anthropic-api-key-here
   
   # OpenRouter Configuration (Primary AI Provider)
   OPENROUTER_API_KEY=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
   OPENROUTER_BASE_URL=https://openrouter.ai/api/v1
   DEFAULT_AI_PROVIDER=openrouter
   
   # Model Configuration
   DEFAULT_MODEL=deepseek-ai/deepseek-coder-33b-instruct
   FALLBACK_MODEL=gpt-4
   
   # Enterprise Configuration
   ENVIRONMENT=development
   DEBUG=True
   ENABLE_MULTI_TENANCY=true
   ENABLE_SOC2_COMPLIANCE=true
   ENABLE_AUDIT_LOGGING=true
   EOF
   ```

5. **Set up database**
   ```bash
   # Create database
   createdb rheoagens
   
   # Run migrations
   alembic upgrade head
   ```

6. **Start the application**
   ```bash
   cd src
   python main.py
   ```

The API will be available at `http://localhost:8000`

### Docker Setup

```bash
# Build and run with Docker Compose
docker-compose up -d

# View logs
docker-compose logs -f
```

## API Documentation

### Authentication

All API endpoints require authentication using JWT tokens:

```bash
# Login to get token
curl -X POST "http://localhost:8000/api/v1/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"email": "user@example.com", "password": "password"}'

# Use token in subsequent requests
curl -H "Authorization: Bearer <your-token>" \
  "http://localhost:8000/api/v1/agents/"
```

### Core Endpoints

#### Agents
- `POST /api/v1/agents/` - Create new agent
- `GET /api/v1/agents/` - List agents
- `GET /api/v1/agents/{id}` - Get agent details
- `PUT /api/v1/agents/{id}` - Update agent
- `DELETE /api/v1/agents/{id}` - Delete agent
- `POST /api/v1/agents/{id}/execute` - Execute agent
- `GET /api/v1/agents/{id}/metrics` - Get agent metrics

#### AI Providers
- `GET /api/v1/ai/providers` - List available AI providers
- `GET /api/v1/ai/providers/{id}/models` - List models for provider
- `POST /api/v1/ai/test` - Test AI provider
- `GET /api/v1/ai/cost-comparison` - Compare costs across providers
- `GET /api/v1/ai/usage-stats` - Get usage statistics
- `POST /api/v1/ai/optimize` - Get provider recommendations

#### Tasks
- `POST /api/v1/tasks/` - Create new task
- `GET /api/v1/tasks/` - List tasks
- `GET /api/v1/tasks/{id}` - Get task details
- `PUT /api/v1/tasks/{id}` - Update task
- `DELETE /api/v1/tasks/{id}` - Delete task

#### Templates
- `GET /api/v1/agents/templates/` - List agent templates
- `POST /api/v1/agents/from-template/{id}` - Create agent from template

## Usage Examples

### Creating an E-commerce Agent with DeepSeek

```python
import requests

# Create customer segmentation agent using DeepSeek
agent_data = {
    "name": "Customer Segmentation Agent",
    "description": "AI agent for customer segmentation and analysis",
    "agent_type": "ecommerce_agent",
    "industry_module": "ecommerce",
    "model_config": {
        "provider": "openrouter",
        "model": "deepseek-ai/deepseek-coder-33b-instruct",
        "temperature": 0.1,
        "max_tokens": 2000
    },
    "capabilities": ["customer_segmentation", "ltv_prediction"],
    "integrations": ["customer_database", "analytics_platform"],
    "data_sources": ["customer_data", "transaction_history"]
}

response = requests.post(
    "http://localhost:8000/api/v1/agents/",
    json=agent_data,
    headers={"Authorization": f"Bearer {token}"}
)
```

### Executing a Fraud Detection Agent

```python
# Execute fraud detection with cost optimization
execution_data = {
    "operation_type": "fraud_detection",
    "transaction_data": {
        "amount": 1500.00,
        "location": "New York",
        "time": "2024-01-15T14:30:00Z",
        "customer_id": "12345",
        "device_id": "device_789"
    }
}

response = requests.post(
    f"http://localhost:8000/api/v1/agents/{agent_id}/execute",
    json=execution_data,
    headers={"Authorization": f"Bearer {token}"}
)

result = response.json()
print(f"Fraud Risk Score: {result['output_data']['fraud_risk_score']}")
print(f"Cost: ${result['cost_usd']:.4f}")
print(f"AI Provider: {result['metadata']['provider']}")
```

### Comparing AI Provider Costs

```python
# Compare costs across different providers
response = requests.get(
    "http://localhost:8000/api/v1/ai/cost-comparison",
    params={
        "prompt_length": 100,
        "completion_length": 500
    },
    headers={"Authorization": f"Bearer {token}"}
)

comparison = response.json()
print("Most cost-effective option:")
print(f"Provider: {comparison['most_cost_effective']['provider']}")
print(f"Model: {comparison['most_cost_effective']['model']}")
print(f"Cost: ${comparison['most_cost_effective']['total_cost']:.4f}")
```

### Creating a Multi-Agent Workflow

```python
# Create workflow task
workflow_data = {
    "name": "Customer Analysis Workflow",
    "description": "Multi-step customer analysis workflow",
    "task_type": "workflow",
    "workflow_config": {
        "steps": [
            {
                "name": "customer_segmentation",
                "agent_id": segmentation_agent_id,
                "input_mapping": {
                    "customer_data": {"type": "input", "key": "customer_data"}
                }
            },
            {
                "name": "ltv_prediction",
                "agent_id": ltv_agent_id,
                "input_mapping": {
                    "customer_data": {"type": "input", "key": "customer_data"},
                    "segments": {"type": "result", "key": "customer_segmentation"}
                }
            }
        ]
    },
    "input_data": {
        "customer_data": {...}
    }
}

response = requests.post(
    "http://localhost:8000/api/v1/tasks/",
    json=workflow_data,
    headers={"Authorization": f"Bearer {token}"}
)
```

## Cost Optimization

### AI Provider Cost Comparison

| Provider | Model | Cost per 1K tokens | Use Case |
|----------|-------|-------------------|----------|
| **OpenRouter** | DeepSeek Coder 33B | **$0.0002** | Primary operations |
| **OpenRouter** | DeepSeek Coder 6.7B | **$0.0002** | Fast responses |
| OpenAI | GPT-4 | $0.03 | Complex reasoning |
| OpenAI | GPT-4 Turbo | $0.01 | Balanced performance |
| OpenAI | GPT-3.5 Turbo | $0.002 | Simple tasks |
| Anthropic | Claude 3 Opus | $0.015 | Maximum reasoning |
| Anthropic | Claude 3 Sonnet | $0.003 | Balanced performance |
| Anthropic | Claude 3 Haiku | $0.00025 | Fast and cheap |

### Cost Savings

- **95% cost reduction** using DeepSeek vs GPT-4
- **Automatic provider selection** based on task complexity
- **Fallback mechanisms** for reliability
- **Usage analytics** and cost tracking

## Configuration

### Environment Variables

```bash
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/rheoagens

# Redis
REDIS_URL=redis://localhost:6379

# Security
SECRET_KEY=your-secret-key-here
ACCESS_TOKEN_EXPIRE_MINUTES=30

# AI/ML
OPENAI_API_KEY=your-openai-api-key
ANTHROPIC_API_KEY=your-anthropic-api-key

# OpenRouter (Primary Provider)
OPENROUTER_API_KEY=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
OPENROUTER_BASE_URL=https://openrouter.ai/api/v1
DEFAULT_AI_PROVIDER=openrouter

# Model Configuration
DEFAULT_MODEL=deepseek-ai/deepseek-coder-33b-instruct
FALLBACK_MODEL=gpt-4

# Enterprise Features
ENABLE_MULTI_TENANCY=true
ENABLE_SOC2_COMPLIANCE=true
ENABLE_AUDIT_LOGGING=true

# Industry Modules
ENABLE_ECOMMERCE_MODULE=true
ENABLE_FINTECH_MODULE=true
ENABLE_SUPPLY_CHAIN_MODULE=true
ENABLE_HR_MODULE=true

# Performance
MAX_CONCURRENT_AGENTS=100
AGENT_TIMEOUT_SECONDS=300
RATE_LIMIT_PER_MINUTE=100
```

## Security & Compliance

### Enterprise Security Features

- **Multi-tenancy**: Complete tenant isolation
- **Role-based Access Control**: Granular permissions
- **Audit Logging**: Complete audit trail
- **Data Encryption**: End-to-end encryption
- **SOC 2 Compliance**: Built-in compliance framework
- **API Rate Limiting**: Protection against abuse

### Data Privacy

- All data processing is logged and auditable
- Customer data never leaves your infrastructure
- Configurable data retention policies
- GDPR compliance features

## Monitoring & Observability

### Metrics

The platform exposes Prometheus metrics at `/metrics`:

- Agent execution metrics
- API performance metrics
- Database performance metrics
- AI provider usage and costs
- Custom business metrics

### Logging

Structured logging with configurable levels:

```python
import logging
logger = logging.getLogger(__name__)
logger.info("Agent execution started", extra={
    "agent_id": agent_id,
    "user_id": user_id,
    "execution_id": execution_id,
    "ai_provider": "openrouter",
    "ai_model": "deepseek-ai/deepseek-coder-33b-instruct"
})
```

### Health Checks

Health check endpoint at `/api/v1/health/`:

```bash
curl http://localhost:8000/api/v1/health/
```

## Development

### Project Structure

```
src/
├── agents/                 # AI agent implementations
│   ├── base.py            # Base agent framework
│   ├── ecommerce_agent.py # E-commerce intelligence
│   ├── fintech_agent.py   # Fintech risk engine
│   └── runner.py          # Multi-agent orchestration
├── api/                   # API endpoints
│   └── v1/
│       ├── agents.py      # Agent management
│       ├── tasks.py       # Task management
│       ├── auth.py        # Authentication
│       ├── health.py      # Health checks
│       └── ai_providers.py # AI provider management
├── core/                  # Core functionality
│   ├── config.py          # Configuration
│   ├── database.py        # Database setup
│   ├── security.py        # Security utilities
│   └── ai_client.py       # Unified AI client
├── models/                # Database models
│   ├── user.py           # User management
│   ├── agents.py         # Agent models
│   └── task.py           # Task models
└── main.py               # Application entry point
```

### Adding New Agents

1. Create agent class inheriting from `BaseAgent`
2. Implement required methods
3. Register agent in `agents/__init__.py`
4. Add agent type to database models
5. Create API endpoints if needed

Example:

```python
from .base import BaseAgent, AgentContext, AgentResult

class CustomAgent(BaseAgent):
    def __init__(self, config):
        super().__init__(config)
        self.capabilities = ["custom_operation"]
    
    def validate_input(self, input_data):
        # Validate input
        return True
    
    def get_capabilities(self):
        return self.capabilities
    
    async def execute(self, context: AgentContext) -> AgentResult:
        # Implement agent logic using self.call_llm()
        response = await self.call_llm("Your prompt here")
        return AgentResult(success=True, output_data=response)
```

### Testing

```bash
# Run tests
pytest

# Run with coverage
pytest --cov=src

# Run specific test
pytest tests/test_agents.py::test_ecommerce_agent
```

## Deployment

### Production Deployment

1. **Set up production database**
   ```bash
   # Use managed PostgreSQL service
   # Configure connection pooling
   # Set up automated backups
   ```

2. **Configure reverse proxy**
   ```nginx
   server {
       listen 80;
       server_name your-domain.com;
       
       location / {
           proxy_pass http://localhost:8000;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
       }
   }
   ```

3. **Set up monitoring**
   ```bash
   # Prometheus for metrics
   # Grafana for dashboards
   # AlertManager for alerts
   ```

4. **Configure SSL/TLS**
   ```bash
   # Use Let's Encrypt or managed SSL
   # Configure HSTS
   # Set up certificate auto-renewal
   ```

### Docker Production

```yaml
# docker-compose.prod.yml
version: '3.8'
services:
  app:
    build: .
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/rheoagens
      - REDIS_URL=redis://redis:6379
      - OPENROUTER_API_KEY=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
      - DEFAULT_AI_PROVIDER=openrouter
    depends_on:
      - db
      - redis
  
  db:
    image: postgres:13
    environment:
      - POSTGRES_DB=rheoagens
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
    volumes:
      - postgres_data:/var/lib/postgresql/data
  
  redis:
    image: redis:6-alpine
    volumes:
      - redis_data:/data

volumes:
  postgres_data:
  redis_data:
```

## Business Model

### Pricing Tiers

- **Starter**: $2,000/month (up to 10 AI agents)
- **Professional**: $8,000/month (up to 50 AI agents)
- **Enterprise**: $25,000+/month (unlimited agents, custom modules)

### Revenue Streams

1. **Platform Subscription** (70% of revenue)
2. **Professional Services** (20% of revenue)
3. **Industry Modules & Add-ons** (10% of revenue)

### Cost Optimization Benefits

- **95% reduction in AI costs** using DeepSeek vs GPT-4
- **Automatic provider selection** for optimal cost/performance
- **Usage analytics** and cost tracking
- **Predictable pricing** with cost optimization

## Support

### Documentation

- [API Documentation](https://docs.rheoagens.ai)
- [User Guide](https://docs.rheoagens.ai/user-guide)
- [Developer Guide](https://docs.rheoagens.ai/developer-guide)
- [AI Provider Guide](https://docs.rheoagens.ai/ai-providers)

### Community

- [GitHub Issues](https://github.com/your-org/rheoagens/issues)
- [Discord Community](https://discord.gg/rheoagens)
- [Blog](https://blog.rheoagens.ai)

### Enterprise Support

- 24/7 technical support
- Dedicated customer success manager
- Custom development services
- Training and certification programs

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contributing

We welcome contributions! Please see our [Contributing Guide](CONTRIBUTING.md) for details.

---

**RheoAgens** - Transforming Business Operations Through Intelligent AI Agents

*"Every business will be an AI business. We're building the platform that makes that transformation possible."*

**🚀 Powered by OpenRouter & DeepSeek V3.1 - 95% Cost Reduction vs Traditional AI Providers**
