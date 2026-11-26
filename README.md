# LangChain + Pinecone PDF Q&A

Ask natural-language questions about the India Union Budget 2023–24 PDF using a small Retrieval-Augmented Generation (RAG) pipeline.

## How It Works

1. Load PDFs from `documents/`.
2. Split text into overlapping 800-character chunks.
3. Embed chunks with OpenAI and store them in Pinecone.
4. Retrieve the closest chunks for a question and pass them to `gpt-4o-mini` for a context-only answer.

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file:

```env
OPENAI_API_KEY=your_openai_key
PINECONE_API_KEY=your_pinecone_key
```

Place PDFs in `documents/`, open `test.ipynb`, and run the cells in order. The notebook creates a 1,536-dimension Pinecone index named `langchain-pinecone` using cosine similarity.

## Example

```python
query = "How much was the agriculture credit target increased to?"
response = retriever_answers(query)
print(response)
```
