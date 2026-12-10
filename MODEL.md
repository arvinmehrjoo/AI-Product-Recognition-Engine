# Model Architecture and Evaluation

## 1. Model Overview

The product recognition engine is built around a visual feature extraction and similarity-based retrieval approach.

Instead of relying on a conventional fixed-class classification model, the system extracts visual embeddings from product images and uses similarity search to retrieve the most relevant product candidates.

The primary feature extraction backbone is **DINOv2 ViT-S/14**.

## 2. Feature Extraction

DINOv2 is used to extract discriminative visual representations from product images.

- **Model:** DINOv2 ViT-S/14
- **Embedding Dimension:** 384
- **Embedding Type:** L2-normalized feature vectors
- **Main Purpose:** Visual representation and product similarity comparison

The extracted embeddings provide a numerical representation of each product's visual characteristics.

## 3. Recognition Pipeline

The recognition process consists of the following stages:

1. Image acquisition from controlled camera views.
2. Image quality assessment.
3. Visual feature extraction using DINOv2.
4. Embedding generation and normalization.
5. Similarity-based vector search.
6. Candidate product retrieval and ranking.
7. Multi-view verification.
8. Product identification through SKU mapping.
9. Product information retrieval from the database.

## 4. Dataset

The updated evaluation dataset contains:

| Dataset Property | Value |
|---|---:|
| Total Images | 1,513 |
| Unique Products | 900 |

The dataset is used to evaluate the engine's ability to distinguish between different retail products based on their visual representations.

## 5. Retrieval Evaluation

The latest reported evaluation results are:

| Evaluation Metric | Accuracy |
|---|---:|
| Top-1 Accuracy | 76% |
| Top-5 Accuracy | 87% |

**Top-1 Accuracy:** The correct product is retrieved as the highest-ranked candidate.

**Top-5 Accuracy:** The correct product appears among the five highest-ranked candidates.

These results indicate the engine's ability to retrieve the correct product from a collection of 900 unique products.

## 6. Technical Approach

The system uses an embedding-based retrieval architecture rather than depending exclusively on a fixed classification layer.

Key characteristics include:

- Deep visual feature extraction.
- High-dimensional embedding representation.
- Vector similarity search.
- Ranked candidate retrieval.
- Multi-view product verification.
- SKU-based product identification.
- Database integration for product information retrieval.

## 7. Implementation Status

The following components have been implemented:

- DINOv2-based visual feature extraction.
- Embedding generation and normalization.
- Vector similarity retrieval.
- Product candidate ranking.
- Multi-view recognition and verification.
- SKU identification.
- Database connectivity and product information retrieval.

Automated shopping cart management, transaction processing, and invoice generation are considered future development stages.
