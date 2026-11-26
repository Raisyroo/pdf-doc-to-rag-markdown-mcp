# PDF & Web Document to RAG-Ready Markdown, Tables & Chunks (AI Agent / MCP)

Copy-paste **Python, LangChain/RAG, n8n, and Claude/Cursor MCP Server** integration kit for the **[PDF & Web to RAG Markdown, Tables & Chunks](https://apify.com/idyllic_throne_j72/pdf-doc-to-rag-markdown-mcp)** Actor on Apify Store.

## What It Returns (In One Fast API / MCP Call)
- **Clean LLM-Ready Markdown (`markdown`):** Page-delimited text ready for prompts and vector DBs.
- **Structured PDF Tables (`tables`):** Extracted JSON row arrays with page numbers.
- **Overlapping RAG Chunks (`chunks`):** Pre-split `chunk_index`, `page_number`, `char_count`, `est_tokens`, and `text` ready for Pinecone, Qdrant, Weaviate, Chroma, or LangChain.
- **Fair Billing:** Pay-Per-Event (`$5.00 / 1,000` documents) — **failed URLs are never billed**, and customer `maxTotalChargeUsd` spending limits are strictly enforced.

## Quick Start — Python (Apify REST API)
```python
import os, requests

TOKEN = os.environ["APIFY_TOKEN"]
ACTOR = "idyllic_throne_j72~pdf-doc-to-rag-markdown-mcp"

resp = requests.post(
    f"https://api.apify.com/v2/acts/{ACTOR}/run-sync-get-dataset-items?token={TOKEN}",
    json={
        "urls": ["https://www.w3.org/WAI/ER/tests/xhtml/testfiles/resources/pdf/dummy.pdf"],
        "chunkSizeChars": 2000,
        "chunkOverlapChars": 200,
        "extractTables": True,
    },
    timeout=120,
)
docs = resp.json()
print(f"Extracted {docs[0]['chunk_count']} RAG chunks and {docs[0]['table_count']} tables.")
```

## Quick Start — Claude Desktop / Cursor (Apify MCP Server)
```json
{
  "mcpServers": {
    "apify-pdf-rag": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "idyllic_throne_j72/pdf-doc-to-rag-markdown-mcp"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

## Links & Related Tools
- **Live Actor on Apify Store:** https://apify.com/idyllic_throne_j72/pdf-doc-to-rag-markdown-mcp
- **Also by Us:** [FMCSA Fleet & Semi-Trailer Vehicle Maintenance OOS Intelligence](https://apify.com/idyllic_throne_j72/fmcsa-fleet-oos-maintenance-intel) ([GitHub](https://github.com/Raisyroo/fmcsa-fleet-oos-intelligence))
