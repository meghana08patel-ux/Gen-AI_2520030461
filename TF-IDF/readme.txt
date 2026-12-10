Overview
This notebook demonstrates TF-IDF (Term Frequency–Inverse Document Frequency), a text vectorization technique used in Natural Language Processing (NLP). It converts text documents into numerical vectors based on the importance of words within a document and across a collection of documents.

Objectives
- Understand the concept of TF-IDF text vectorization.
- Convert text documents into numerical representations.
- Create a TF-IDF vectorizer using Scikit-learn.
- Extract and display the vocabulary from sample documents.
- Generate and examine TF-IDF matrices and document vectors.

Libraries and models
- NumPy – Used for numerical operations and array handling.
- Scikit-learn – Provides the TfidfVectorizer() for text vectorization.
- Sentence Transformers – Installed for sentence embedding support.
- Rank-BM25 – Installed for information retrieval and text ranking.
- FAISS-CPU – Installed for efficient similarity search and vector indexing.

Workflow and tasks
1. Install the required libraries: NumPy, Scikit-learn, Sentence Transformers, Rank-BM25, and FAISS-CPU.
2. Import TfidfVectorizer from sklearn.feature_extraction.text.
3. Create five sample documents related to machine learning, deep learning, artificial intelligence, and neural networks.
4. Create a TF-IDF vectorizer using TfidfVectorizer().
5. Convert the sample documents into TF-IDF numerical vectors using fit_transform().
6. Display the vocabulary extracted from all the documents using get_feature_names_out().
7. Generate and display the TF-IDF matrix using toarray().
8. Display individual document vectors along with their corresponding text.
9. Complete the TF-IDF vectorization experiment.

Expected output
The notebook displays:
- The vocabulary extracted from the five sample documents.
- The TF-IDF matrix containing numerical values representing word importance.
- Individual TF-IDF vectors for each document.