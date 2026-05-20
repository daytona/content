---
title: "Browser History Embedding with ChromaDB"
description: "Learn how to build a semantic search engine for your browser history using ChromaDB, local embeddings, and Daytona."
tags: ["python", "chromadb", "ai", "embeddings", "search"]
author: "Manus AI"
---

# Building a Semantic Search Engine for Your Browser History with ChromaDB

Have you ever tried to find a website you visited last week, but you can only remember the *concept* of what it was about, not the exact title or URL? Standard browser history search relies on exact keyword matching, which fails when you search for "machine learning tutorial" but the page was titled "Intro to Neural Networks."

In this guide, we'll solve this problem by building a **semantic search engine** for your browser history using [ChromaDB](https://www.trychroma.com/) and the `nkkko/history` repository. We'll use [Daytona](https://www.daytona.io/) to instantly spin up a standardized development environment, ensuring all dependencies and vector database requirements work perfectly out of the box.

## What We Are Building

We will set up a Python application that:
1. Takes an exported `.csv` of your Chrome browser history.
2. Converts the titles and URLs into **vector embeddings** (mathematical representations of meaning).
3. Stores these embeddings in a local ChromaDB vector database.
4. Allows you to search your history using natural language queries, filtering by domain, visit count, and date.

### Understanding Embeddings

Before we dive into the code, it's crucial to understand what embeddings are. 

An **embedding** is a way to represent text as an array of numbers (a vector) in a high-dimensional space. Words or sentences with similar meanings are placed closer together in this space. 

When you search for "AI coding assistant," the embedding model converts your query into a vector. ChromaDB then calculates the distance between your query vector and all the vectors in your browser history. The closest vectors are returned as the most relevant results, even if they don't share any exact words with your query (e.g., a page titled "GitHub Copilot Guide").

The `nkkko/history` tool supports two embedding approaches:
- **Local Embeddings (Default):** Uses the `multi-qa-distilbert-cos-v1` model via SentenceTransformers. This runs entirely on your machine, ensuring your browsing history remains 100% private.
- **Azure OpenAI (Optional):** Uses Azure's `text-embedding-3-small` model for potentially higher accuracy, requiring an API key.

## Prerequisites

To follow this guide, you will need:
1. **Daytona** installed on your machine.
2. An export of your Chrome browser history. You can use the [Export Chrome History](https://chromewebstore.google.com/detail/export-chrome-history/dihloblpkeiddiaojbagoecedbfpifdj) extension to save your history as a `.csv` file.

## Step 1: Setting Up the Daytona Workspace

Vector databases and machine learning libraries often have complex system dependencies. Daytona eliminates this friction by creating a containerized workspace with everything pre-configured.

Run the following command to create and open the workspace:

```bash
daytona create https://github.com/nkkko/history --code
```

Daytona will clone the repository, build the container, and open it in your default IDE (like VS Code).

## Step 2: Installing Dependencies

Once inside your Daytona workspace, open the terminal and install the required Python packages. The repository includes a `requirements.txt` file containing `chromadb`, `sentence-transformers`, `python-dotenv`, and `tqdm`.

```bash
pip install -r requirements.txt
```

*Note: The first time you run the embedding script, it will automatically download the local `multi-qa-distilbert-cos-v1` model, which is about 250MB.*

## Step 3: Embedding Your Browser History

Upload your exported `history.csv` file into the root of your Daytona workspace. 

Now, we will run the script in `--embed` mode. This reads your CSV, generates embeddings for every visited page, and stores them in a local ChromaDB database (created in a `./chroma_db` folder).

```bash
python search.py --embed history.csv
```

You will see a progress bar as the script processes your history. Depending on the size of your history and your machine's CPU, this may take a few minutes.

### How the Embedding Works Under the Hood

If we look at `search.py`, the `embed_csv` function handles this process:

```python
collection.add(
    documents=[f"{row['title']} - {row['url']}"],
    ids=[row['id']],
    metadatas=[{
        "title": row['title'],
        "url": row['url'],
        "date": row['date'],
        "time": row['time'],
        "visitCount": int(row['visitCount']),
        "typedCount": int(row['typedCount']),
        "transition": row['transition']
    }]
)
```

Notice that the actual text being embedded (the `document`) is a combination of the page title and the URL. The rest of the data (date, visit count, etc.) is stored as **metadata**. This allows us to perform semantic searches on the meaning of the page, while using the metadata for exact filtering later.

## Step 4: Searching Your History

Once the embedding process is complete, you can start searching. Let's try a semantic search:

```bash
python search.py "learning about vector databases"
```

The output will look something like this:

```text
1. ChromaDB - The AI-native open-source embedding database
   URL: https://www.trychroma.com/
   Date: 05/15/2026 Time: 14:30:22
   Visit Count: 5
   Typed Count: 1
   Transition: link
   Relevance: 0.85

2. Pinecone vs Milvus Comparison
   URL: https://example.com/vector-db-comparison
   Date: 05/10/2026 Time: 09:15:00
   Visit Count: 2
   Typed Count: 0
   Transition: link
   Relevance: 0.72
```

### Advanced Filtering

The true power of this tool comes from combining semantic search with metadata filtering. The script provides several flags:

- `--domain`: Restrict results to a specific website.
- `--newest`: Sort the semantic matches by date.
- `--visit-count`: Only show pages you've visited at least X times.

For example, to find articles about Python that you've visited at least 3 times, specifically on GitHub, sorted by the most recent:

```bash
python search.py "python programming tutorials" --domain github.com --visit-count 3 --newest
```

## Optional: Using Azure OpenAI Embeddings

If you prefer to use Azure's embedding models instead of the local SentenceTransformers model, you can configure the environment variables.

Create a `.env` file in your Daytona workspace:

```env
AZURE_API_VERSION=2023-05-15
AZURE_ENDPOINT=https://your-resource-name.openai.azure.com/
AZURE_OPENAI_API_KEY=your_api_key_here
```

Then, simply append the `--azure` flag to your commands:

```bash
# To embed using Azure
python search.py --embed history.csv --azure

# To search using Azure
python search.py "machine learning" --azure
```

## Conclusion

By combining Daytona's frictionless environments with ChromaDB and local embedding models, you've successfully built a private, AI-powered search engine for your own browsing data. You no longer have to rely on exact keyword matches to find that one article you read last month—you can search by meaning and concept.

To clean up your environment when you're done, simply run:

```bash
daytona delete
```

Happy searching!
