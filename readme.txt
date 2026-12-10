Overview
This notebook demonstrates sentence embedding generation using Sentence Transformers. It uses the pretrained all-MiniLM-L6-v2 model to convert sentences into numerical vector representations (embeddings) that capture their semantic meaning.

Objectives
- Understand the concept of sentence embeddings.
- Load a pretrained Sentence Transformer model.
- Convert text sentences into numerical vector representations.
- Explore the dimensions of generated embeddings.
- Display and examine embedding values for individual sentences.

Libraries and models
- Sentence Transformers – Used to generate sentence embeddings.
- all-MiniLM-L6-v2 – Pretrained sentence embedding model used to convert sentences into dense numerical vectors.
- NumPy – Used internally for handling embedding arrays.

Workflow and tasks
1. Import SentenceTransformer from the Sentence Transformers library.
2. Load the pretrained all-MiniLM-L6-v2 model.
3. Create five sample sentences related to machine learning, artificial intelligence, Python, and computer science.
4. Display the total number of input sentences.
5. Display the dimensions of the generated embedding matrix using embeddings.shape.
6. Print each sentence along with its corresponding numerical embedding.
7. Extract and display the first five values of each sentence embedding.
8. Complete the sentence embedding experiment.

Expected output
The notebook displays:
- The total number of input sentences 
- The embedding dimensions
- Numerical embedding vectors for all five sentences.
- The first five numerical values of each embedding.