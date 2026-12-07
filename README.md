# Azure Text Embedding Models

<details markdown="1">
<summary><b>References</b> (click to expand)</summary>

-  [Voyage 3 Large announcement](https://blog.voyageai.com/2025/01/07/voyage-3-large/)
-  [text-embedding-3-large](https://platform.openai.com/docs/models/text-embedding-3-large#:~:text=text-embedding-3-large%20is%20our%20most%20capable%20embedding,english%20and%20non-english%20tasks.)
-  [Embedding Leaderboard](https://huggingface.co/spaces/mteb/leaderboard) - reports
-  [The Legacy MTEB Leaderboard repository](https://github.com/embeddings-benchmark/leaderboard?tab=readme-ov-file) - explanation and relevant links 
-  [Massive Text Embedding Benchmark](https://github.com/embeddings-benchmark/mteb) - open source how it was created
-  [Model leaderboards in Azure AI Foundry portal (preview)](https://learn.microsoft.com/en-us/azure/ai-foundry/concepts/model-benchmarks)
-  [Explore models in Microsoft Foundry](https://ai.azure.com/)
-  [Chunk large documents for vector search solutions in Azure AI Search](https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-chunk-documents)

</details>


<details markdown="1">
<summary><b>Table of contents</b> (click to expand)</summary>

- [Recommendations for Alternative & Upcoming Embedding Models in Azure](#recommendations-for-alternative-upcoming-embedding-models-in-azure)
    - [Azure OpenAI](#azure-openai)
    - [Azure AI Foundry](#azure-ai-foundry)
    - [Azure Marketplace](#azure-marketplace)
- [How Azure AI Search Can Help Optimize Embedding Performance](#how-azure-ai-search-can-help-optimize-embedding-performance)

</details>


## Recommendations for Alternative & Upcoming Embedding Models in Azure

The following are examples to evaluate, not a guarantee of current availability.
Check the model catalog or Marketplace listing for your subscription, region,
deployment type, terms, pricing, lifecycle and quota. Benchmark retrieval
quality, latency and cost with your own data rather than assuming rankings.

| **Model** | **Platform** | **Strengths** | **Limitations** | **Best Use Cases** |
|-----------|--------------|---------------|------------------|---------------------|
| `voyage-3` | Marketplace offer to verify | General-purpose embeddings | Check offer and integration availability | Retrieval evaluation |
| `voyage-3-lite` | Marketplace offer to verify | Smaller general-purpose model | Evaluate quality and latency | Retrieval evaluation |
| `voyage-finance-2` | Marketplace offer to verify | Finance-oriented embeddings | Evaluate against alternatives | Financial retrieval |
| `voyage-law-2` | Marketplace offer to verify | Legal-oriented embeddings | Evaluate against alternatives | Legal retrieval |
| `voyage-multilingual-2` | Marketplace offer to verify | Multilingual embeddings | Evaluate target languages | Multilingual retrieval |
| `text-embedding-ada-002` | Azure OpenAI / AI Foundry | Legacy model, fast and inexpensive, widely supported | Lower semantic quality, outdated compared to newer models | Lightweight search, prototyping, low-cost RAG |
| `text-embedding-3-small` | Azure OpenAI / AI Foundry | Fast, cost-effective, configurable, good for short texts | Lower accuracy on nuanced or complex queries | Chat summarization, real-time applications, indexing |
| `text-embedding-3-large` | Azure OpenAI / AI Foundry | High semantic fidelity, multilingual, robust across domains | Higher latency and cost, batch quirks | Semantic search, multilingual corpora, recommendation systems |
| `embed-v-4-0` | Azure AI Foundry | High-performance, optimized for retrieval and RAG, scalable | Newer model with limited public benchmarks | Advanced RAG pipelines, enterprise search, hybrid retrieval |
| `Cohere-embed-v3-multilingual` | Azure AI Foundry | Historical multilingual embedding example | Deprecated; see lifecycle note below | Existing workloads planning migration |
| `Cohere-embed-v3-english` | Azure AI Foundry | Historical English embedding example | Deprecated; see lifecycle note below | Existing workloads planning migration |

> **Note:**
> Cohere Embed v3 English and multilingual were deprecated November 15, 2026,
> and retire February 15, 2027. Do not select them for new workloads. Consult
> Microsoft's [integrated vectorization guidance](https://learn.microsoft.com/en-us/azure/search/vector-search-integrated-vectorization-ai-studio)
> for migration and current native integration limitations. Voyage 3 Large was
> announced in January 2025; check current offer availability before using it.

### Azure OpenAI

> - `text-embedding-ada-002`
> - `text-embedding-3-large`
> - `text-embedding-3-small`

1. Go to your Azure OpenAI Platform:

     <img width="1916" height="840" alt="image" src="https://github.com/user-attachments/assets/424f2d85-37e4-4e74-b303-2e8c5a23a864" />

2. Under `Model catalog`, filter by `Inference task` > `Embeddings`:

     <img width="1905" height="848" alt="image" src="https://github.com/user-attachments/assets/8747ad65-bf2b-4fdd-bdb8-6ad505b4ebdf" />

     <img width="1893" height="695" alt="image" src="https://github.com/user-attachments/assets/8d822c1d-04fd-49ba-a514-1a3f74e24cdc" />

### Azure AI Foundry

> - `embed-v-4-0`
> - `Cohere-embed-v3-multilingual` and `Cohere-embed-v3-english` (deprecated; existing workloads only)
> - `text-embedding-ada-002`
> - `text-embedding-3-large`
> - `text-embedding-3-small`

1. Go to your Azure AI Foundry Platform:

    <img width="1897" height="791" alt="image" src="https://github.com/user-attachments/assets/f56fc29b-2276-4998-9f0c-226e4329ca78" />

2. Under `Model catalog`, filter by `Inference task` > `Embeddings`:

    <img width="1907" height="847" alt="image" src="https://github.com/user-attachments/assets/45b1676c-8c5b-4084-be19-4eeb56e8f961" />

### Azure Marketplace

> [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps?search=embedding&page=1):
> - `voyage-3 Embedding Model`
> - `voyage-3-lite Embedding Model`
> - `voyage-finance-2 Embedding Model`
> - `voyage-law-2 Embedding Model`
> - `voyage-multilingual-2 Embedding Model`

<img width="1900" height="837" alt="image" src="https://github.com/user-attachments/assets/0eac2f90-bf75-45cf-aa06-5e4420dc8be5" />

## How Azure AI Search Can Help Optimize Embedding Performance

> Azure AI Search can use external vectors or orchestrate supported embedding
> models through integrated vectorization, including supported Foundry models
> and custom skills/vectorizers. Support varies by model and integration; see
> [integrated vectorization](https://learn.microsoft.com/en-us/azure/search/vector-search-integrated-vectorization).

> **Tip:**
> Use Azure AI Foundry to experiment with multiple embedding models and benchmark their performance before committing to production.

<details markdown="1">
<summary><b>Vector search capabilities</b> (click to expand)</summary>

> Azure AI Search supports robust vector search features that allow you to fully leverage embeddings generated externally (e.g., from OpenAI, Voyage, Cohere):

- Accepts compatible **custom embeddings** from external models; check vector
  dimensions, field type and model-specific similarity requirements.
- Supports **semantic similarity search** using metrics like cosine similarity and dot product, enabling nuanced matching beyond keyword overlap.
- Handles **large-scale indexing** and **low-latency retrieval**, ideal for enterprise-grade applications with millions of documents.
- Integrates with **hybrid search pipelines**, combining vector and keyword search to improve both precision and recall.

> Example Use Cases:

- Intelligent document retrieval for legal or financial archives.
- FAQ matching and chatbot grounding using semantic similarity.
- Product recommendation systems based on user intent embeddings.

</details>

<details markdown="1">
<summary><b>Performance optimization tips</b> (click to expand)</summary>

> To maximize efficiency and relevance in embedding-based search, consider these strategies:

1. **Choose embedding size wisely**: Smaller embeddings (e.g., 512–1024) reduce latency and storage costs, ideal for mobile or real-time apps.
2. **Batch embedding generation**: Pre-process documents in bulk to reduce API calls and improve throughput.
3. **Evaluate domain-specific models**: Compare them against general-purpose models using representative relevance judgments.
4. **Monitor vector DB costs**: Larger embeddings increase storage and query costs, balance precision with efficiency.
5. **Leverage hybrid search**: Combine keyword and vector search to handle both exact and fuzzy matches, especially in noisy datasets.
6. **Follow model-specific preprocessing**: Deduplicate content where appropriate and normalize vectors only when compatible with the model and chosen similarity metric.

</details>

<details markdown="1">
<summary><b>Integration strategy</b> (click to expand)</summary>

> Azure AI Search is designed to integrate seamlessly with external embedding pipelines. Here's how to build a modular and scalable setup:

- **Generate embeddings externally** using models from Azure OpenAI (`text-embedding-3-large`, `text-embedding-3-small`), Voyage AI (`voyage-3`, `voyage-multilingual-2`), or Cohere (`embed-v3` series).
- **Store embeddings** in Azure AI Search vector fields, which are optimized for fast similarity search and scalable indexing.
- **Query using embedded vectors** to perform semantic matching, enabling intelligent document retrieval, contextual search, and RAG workflows.
- **Automate updates**: Use Azure Functions or Logic Apps to refresh embeddings when documents change, keeping your index up-to-date.

> Example Workflow:

1. Use `text-embedding-3-large` to embed support tickets.
2. Store vectors in Azure AI Search.
3. Embed user questions with the same model and dimensions, or configure a
   compatible query-time vectorizer, to retrieve similar tickets.
4. Combine with keyword filters for precision.

</details>


[Continue to the Azure AI Search guide](https://cloud2br-msftlearninghub.github.io/Azure-Text-Embedding-Overview/ai-search/)
