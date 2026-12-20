\# RAG Document Q\&A Assistant



A Document Question Answering Assistant built using \*\*Retrieval-Augmented Generation (RAG)\*\*. It retrieves relevant information from a custom knowledge base and generates answers grounded in the provided documents.



\## Project Overview



This project demonstrates how RAG can be used to build a document-based question-answering system that provides source citations and refuses questions that cannot be answered using the available documents.



\## Dataset



Three educational documents were used, containing approximately 3,363 words in total:



\- Artificial Intelligence

\- Machine Learning

\- Deep Learning



\## Key Features



\- Document loading and text processing

\- Text chunking

\- Embeddings generation

\- Semantic search and vector retrieval

\- Context-based answer generation

\- Source citations

\- Refusal of unanswerable and unrelated questions

\- Retrieval and answer evaluation

\- Prompt injection safety testing



\## RAG Pipeline



1\. \*\*Document Loading:\*\* Load the source documents.

2\. \*\*Chunking:\*\* Split documents into smaller text segments.

3\. \*\*Embedding Generation:\*\* Convert text chunks into vector representations.

4\. \*\*Vector Storage:\*\* Store embeddings for retrieval.

5\. \*\*Retrieval:\*\* Find relevant chunks based on the user's question.

6\. \*\*Generation:\*\* Generate an answer using the retrieved context.

7\. \*\*Citation \& Evaluation:\*\* Verify sources and evaluate answer quality.



\## Experiments and Evaluation



Different chunk sizes and retrieval counts (K) were tested to evaluate:



\- Answer correctness

\- Retrieval relevance

\- Citation accuracy

\- Faithfulness

\- Off-topic question refusal



Prompt injection safety testing was also performed.



\## Technologies Used



\- Python

\- OpenAI API

\- LangChain

\- ChromaDB

\- Embeddings

\- Vector Search

\- RAG



\## Project Structure



```text

RAG-Document-QA-Assistant/

│

├── documents/

│   ├── artificial\_intelligence.txt

│   ├── machine\_learning.txt

│   └── deep\_learning.txt

│

├── Master\_Notebook.ipynb

├── LaibaIrshad\_RAG\_Summary.pdf

├── Colab\_Link.txt

└── README.md

```



\## How to Run



1\. Clone this repository.

2\. Open `Master\_Notebook.ipynb` in Google Colab or Jupyter Notebook.

3\. Install the required dependencies using the setup cell.

4\. Configure your `OPENAI\_API\_KEY` securely using environment variables or Colab Secrets.

5\. Run the notebook cells in sequence.

6\. Explore the RAG implementation and evaluation experiments.



\*\*Note:\*\* An OpenAI API key is required for the API-based experiments. Never share or commit your API key.



\## Author



\*\*Laiba Irshad\*\*



GitHub: \[laiba-irshad](https://github.com/laiba-irshad)



