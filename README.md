# Initialise uv project
uv init

# Create virtual enviroment
uv venv

# Activate the virtual environment
source .venv/bin/activate

# Install required packages
uv pip install -r required_packages.txt

## What This Project Does (Beginner Friendly)

This project builds a simple Incident Resolution Assistant using a RAG pipeline.

RAG means Retrieval-Augmented Generation:
- Retrieval: find similar old incidents from your incident dataset.
- Generation: ask an LLM to suggest a likely root cause and resolution using those incidents.

The main workflow is in `incident_data_prep.ipynb`.

### Step-by-step flow in the notebook

1. Load incident data from Excel
- Reads selected columns like Group, CI, Summary, and Resolution.
- Standardizes column names to lowercase.

2. Clean text
- Removes HTML/XML tags and special characters.
- Lowercases text and normalizes spacing.
- Applies the same cleaning to key text fields.

3. Remove duplicates
- Drops repeated records using `incident id` so duplicate tickets are not embedded twice.

4. Build documents and metadata
- Creates one combined text document per incident.
- Keeps metadata like impact, urgency, and priority.

5. Create embeddings
- Uses a sentence-transformer model to convert each incident document into a vector.

6. Store vectors in ChromaDB
- Saves IDs, vectors, documents, and metadata in a persistent local vector database.

7. Retrieve similar incidents for a new query
- Converts user query to an embedding.
- Runs vector similarity search in ChromaDB.

8. Build an LLM prompt
- Formats retrieved incidents into a clear context block.
- Adds instructions asking for root cause, recommendation, confidence, and supporting incident IDs.

9. Generate final recommendation with Ollama
- Sends prompt to local model (`llama3.1`) through Ollama.
- Returns a grounded recommendation.

## Libraries Used

- `pandas`
	- Reads and transforms tabular incident data.

- `re` (Python built-in regex module)
	- Cleans and normalizes raw text.

- `sentence-transformers`
	- Creates text embeddings (numeric vectors) for semantic search.

- `chromadb`
	- Stores and retrieves vectors and metadata.

- `ollama`
	- Connects to your local LLM to generate final answers.

## Output You Get

Given a user issue, the pipeline returns:
- Likely root cause
- Recommended resolution
- Confidence level
- Similar incident IDs used as evidence

This helps make support recommendations more consistent and evidence-based.