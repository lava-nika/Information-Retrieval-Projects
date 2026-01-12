# Information Retrieval Projects
This repository contains the implementation of the full modern IR stack from scratch, including: 
* evaluation metrics
* inverted indexes with compression
* classical ranking models (VSM, BM25, QL)
* RM1/RM3 feedback
* TextRank
* TF-IDF K-means clustering
* LambdaMART
* dense dual-encoder with FAISS
  
Efficient indexing structures have been built using variable byte encoding and delta encoding for compression. Query expansion techniques using pseudo-relevance feedback have been developed. 
Learning-to-rank models are implemented using gradient boosting. The neural retrieval systems are created using BERT-based dense encoders and approximate nearest neighbor search with FAISS for fast similarity matching at scale.
