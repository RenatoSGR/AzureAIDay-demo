# Agents Unleashed: Design, Deploy, Transform with Azure AI

Welcome to the **Azure AI Day** demo repository! This project showcases how to design, deploy, and transform intelligent applications using Azure AI Foundry, Retrieval-Augmented Generation (RAG), and data agents on Microsoft Fabric.

## 🚀 Overview

This repository contains demos and examples for building next-generation AI agents that can:
- Understand and process natural language queries
- Access and reason over enterprise data
- Orchestrate complex workflows
- Provide accurate, context-aware responses

### Key Technologies

- **Azure AI Foundry**: Comprehensive platform for building, evaluating, and deploying AI solutions
- **RAG (Retrieval-Augmented Generation)**: Enhance LLM responses with relevant data from your knowledge base
- **Microsoft Fabric**: Unified analytics platform for data integration and intelligent agents
- **Azure OpenAI Service**: Power your agents with state-of-the-art language models

## 📋 What You'll Learn

1. **Design** - Architect AI agent solutions that meet real-world business needs
2. **Deploy** - Implement and operationalize agents using Azure AI Foundry
3. **Transform** - Leverage RAG and Fabric to create data-driven intelligent applications

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   Azure AI Foundry                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │ Agent Design │  │  Evaluation  │  │  Deployment  │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
└─────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────┐
│              Azure OpenAI Service                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │   GPT-4o     │  │  Embeddings  │  │   Chat API   │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
└─────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────┐
│         RAG Pipeline & Knowledge Base                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │ Vector Store │  │  Semantic    │  │   Document   │ │
│  │   (AI Search)│  │   Chunking   │  │   Processing │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
└─────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────┐
│              Microsoft Fabric                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │ Data Agents  │  │  Lakehouses  │  │  Real-time   │ │
│  │              │  │              │  │  Analytics   │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
└─────────────────────────────────────────────────────────┘
```

## 🎯 Key Features

### 1. AI Agent Framework
- Multi-turn conversational agents
- Tool and function calling capabilities
- Memory and context management
- Agent orchestration and chaining

### 2. RAG Implementation
- Document ingestion and preprocessing
- Semantic search with Azure AI Search
- Hybrid search (vector + keyword)
- Dynamic prompt augmentation

### 3. Data Agents on Fabric
- Direct integration with Fabric lakehouses
- Real-time data access and analytics
- SQL and KQL query generation
- Data visualization and reporting

### 4. Enterprise-Ready
- Security and compliance controls
- Responsible AI guardrails
- Monitoring and observability
- Scalable deployment patterns

## 📚 Prerequisites

Before getting started, ensure you have:

- **Azure Subscription** with appropriate permissions
- **Azure OpenAI Service** access (GPT-4o, GPT-4, or GPT-3.5-turbo)
- **Microsoft Fabric** capacity and workspace
- **Azure AI Foundry** project setup
- **Development Environment**:
  - Python 3.10 or higher
  - Visual Studio Code or preferred IDE
  - Git for version control

## 🛠️ Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/RenatoSGR/AzureAIDay-demo.git
cd AzureAIDay-demo
```

### 2. Configure Azure Resources

Create and configure the following Azure resources:

```bash
# Set variables
RESOURCE_GROUP="rg-azureaiday"
LOCATION="eastus"
OPENAI_SERVICE="openai-azureaiday"
AI_FOUNDRY_PROJECT="aifoundry-agents"

# Create resource group
az group create --name $RESOURCE_GROUP --location $LOCATION

# Create Azure OpenAI Service
az cognitiveservices account create \
  --name $OPENAI_SERVICE \
  --resource-group $RESOURCE_GROUP \
  --kind OpenAI \
  --sku S0 \
  --location $LOCATION

# Deploy models (GPT-4o and embeddings)
az cognitiveservices account deployment create \
  --name $OPENAI_SERVICE \
  --resource-group $RESOURCE_GROUP \
  --deployment-name gpt-4o \
  --model-name gpt-4o \
  --model-version "2024-08-06" \
  --model-format OpenAI \
  --sku-capacity 10 \
  --sku-name "Standard"
```

### 3. Set Up Microsoft Fabric

1. Navigate to [Microsoft Fabric](https://app.fabric.microsoft.com/)
2. Create a new workspace for your AI agents
3. Create a Lakehouse for data storage
4. Configure data connections and permissions

### 4. Initialize AI Foundry Project

1. Go to [Azure AI Foundry](https://ai.azure.com/)
2. Create a new project
3. Connect your Azure OpenAI Service
4. Set up your development environment

### 5. Install Dependencies

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install required packages
pip install azure-ai-inference
pip install azure-search-documents
pip install openai
pip install semantic-kernel
pip install microsoft-fabric-client
pip install python-dotenv
pip install langchain
```

### 6. Configure Environment Variables

Create a `.env` file in the project root:

```env
# Azure OpenAI
AZURE_OPENAI_ENDPOINT=https://your-openai-service.openai.azure.com/
AZURE_OPENAI_API_KEY=your-api-key
AZURE_OPENAI_DEPLOYMENT=gpt-4o
AZURE_OPENAI_API_VERSION=2024-08-01-preview

# Azure AI Search
AZURE_SEARCH_ENDPOINT=https://your-search-service.search.windows.net
AZURE_SEARCH_API_KEY=your-search-api-key
AZURE_SEARCH_INDEX_NAME=your-index-name

# Microsoft Fabric
FABRIC_WORKSPACE_ID=your-workspace-id
FABRIC_LAKEHOUSE_ID=your-lakehouse-id
FABRIC_TENANT_ID=your-tenant-id
FABRIC_CLIENT_ID=your-client-id
FABRIC_CLIENT_SECRET=your-client-secret

# AI Foundry
AI_FOUNDRY_PROJECT_CONNECTION_STRING=your-connection-string
```

## 💡 Usage Examples

### Example 1: Simple Conversational Agent

```python
from azure.ai.inference import ChatCompletionsClient
from azure.core.credentials import AzureKeyCredential

# Initialize client
client = ChatCompletionsClient(
    endpoint=os.getenv("AZURE_OPENAI_ENDPOINT"),
    credential=AzureKeyCredential(os.getenv("AZURE_OPENAI_API_KEY"))
)

# Create agent conversation
messages = [
    {"role": "system", "content": "You are a helpful AI assistant."},
    {"role": "user", "content": "What is RAG and how does it work?"}
]

response = client.complete(messages=messages)
print(response.choices[0].message.content)
```

### Example 2: RAG-Powered Agent

```python
from azure.search.documents import SearchClient
from azure.core.credentials import AzureKeyCredential

# Initialize search client
search_client = SearchClient(
    endpoint=os.getenv("AZURE_SEARCH_ENDPOINT"),
    index_name=os.getenv("AZURE_SEARCH_INDEX_NAME"),
    credential=AzureKeyCredential(os.getenv("AZURE_SEARCH_API_KEY"))
)

def rag_query(user_question):
    # 1. Retrieve relevant documents
    results = search_client.search(
        search_text=user_question,
        top=3,
        select=["content", "title"]
    )
    
    # 2. Augment prompt with context
    context = "\n".join([doc["content"] for doc in results])
    augmented_prompt = f"Context:\n{context}\n\nQuestion: {user_question}"
    
    # 3. Generate response
    messages = [
        {"role": "system", "content": "Answer questions using the provided context."},
        {"role": "user", "content": augmented_prompt}
    ]
    
    response = client.complete(messages=messages)
    return response.choices[0].message.content

# Use the RAG agent
answer = rag_query("How do I implement agents in Azure AI Foundry?")
print(answer)
```

### Example 3: Data Agent with Fabric

```python
from microsoft.fabric import FabricClient
from azure.identity import DefaultAzureCredential

# Initialize Fabric client
fabric_client = FabricClient(
    workspace_id=os.getenv("FABRIC_WORKSPACE_ID"),
    credential=DefaultAzureCredential()
)

def query_data_agent(natural_language_query):
    # 1. Convert natural language to SQL
    sql_prompt = f"""Convert this question to SQL for a sales database:
    Question: {natural_language_query}
    
    Available tables: customers, orders, products, sales
    """
    
    messages = [
        {"role": "system", "content": "You are a SQL expert."},
        {"role": "user", "content": sql_prompt}
    ]
    
    response = client.complete(messages=messages)
    sql_query = response.choices[0].message.content
    
    # 2. Execute query on Fabric lakehouse
    results = fabric_client.execute_query(
        lakehouse_id=os.getenv("FABRIC_LAKEHOUSE_ID"),
        query=sql_query
    )
    
    # 3. Format results for user
    return results

# Use the data agent
results = query_data_agent("What were the top 5 products sold last month?")
print(results)
```

## 🧠 Key Concepts

### Agent Design Patterns

1. **Simple Agents**: Single-turn question-answering
2. **Conversational Agents**: Multi-turn dialogues with memory
3. **Tool-Using Agents**: Agents that can call functions and APIs
4. **Multi-Agent Systems**: Coordinated agents working together

### RAG Best Practices

- **Chunking Strategy**: Optimize document segmentation for retrieval
- **Embedding Quality**: Use appropriate embedding models
- **Hybrid Search**: Combine vector and keyword search
- **Reranking**: Improve relevance of retrieved documents
- **Prompt Engineering**: Design effective augmented prompts

### Fabric Integration Patterns

- **Real-time Analytics**: Query live data from lakehouses
- **Data Pipeline Agents**: Automate ETL and data transformation
- **Business Intelligence Agents**: Generate insights and visualizations
- **Predictive Agents**: Combine historical data with ML models

## 🔐 Security & Responsible AI

### Security Considerations

- Use Azure Key Vault for secrets management
- Implement Azure AD authentication
- Enable network security and private endpoints
- Apply data encryption at rest and in transit

### Responsible AI Practices

- Implement content filtering and safety checks
- Monitor for bias and fairness
- Provide transparency in agent responses
- Enable human oversight and intervention
- Follow Microsoft's Responsible AI principles

## 📊 Monitoring & Optimization

### Performance Metrics

- Response latency and throughput
- Token usage and costs
- Retrieval accuracy (for RAG)
- User satisfaction scores

### Tools for Monitoring

- Azure AI Foundry evaluation tools
- Application Insights
- Azure Monitor
- Custom logging and telemetry

## 🤝 Contributing

We welcome contributions! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📖 Resources

### Documentation

- [Azure AI Foundry Documentation](https://learn.microsoft.com/azure/ai-studio/)
- [Azure OpenAI Service](https://learn.microsoft.com/azure/cognitive-services/openai/)
- [Microsoft Fabric Documentation](https://learn.microsoft.com/fabric/)
- [Azure AI Search](https://learn.microsoft.com/azure/search/)

### Tutorials & Samples

- [Build RAG applications](https://learn.microsoft.com/azure/ai-studio/tutorials/deploy-chat-web-app)
- [Create AI agents](https://learn.microsoft.com/azure/ai-studio/how-to/develop-agents)
- [Fabric data science](https://learn.microsoft.com/fabric/data-science/)

### Community

- [Azure AI Blog](https://techcommunity.microsoft.com/category/azure-ai-services/blog)
- [Microsoft Fabric Community](https://community.fabric.microsoft.com/)
- [GitHub Discussions](https://github.com/RenatoSGR/AzureAIDay-demo/discussions)

## 🎓 Learning Path

1. **Fundamentals**: Understand Azure AI services and LLMs
2. **RAG Basics**: Learn document retrieval and augmentation
3. **Agent Development**: Build conversational and tool-using agents
4. **Fabric Integration**: Connect agents to enterprise data
5. **Production Deployment**: Scale and operationalize solutions

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Microsoft Azure AI team for Azure AI Foundry
- Azure OpenAI Service team
- Microsoft Fabric team
- Open-source community contributors

## 📧 Contact

For questions or feedback about this demo:

- Open an [issue](https://github.com/RenatoSGR/AzureAIDay-demo/issues)
- Start a [discussion](https://github.com/RenatoSGR/AzureAIDay-demo/discussions)
- Reach out to the session presenter

---

**Happy Building! 🚀**

*Last updated: Azure AI Day 2024*
