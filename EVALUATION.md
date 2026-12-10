# Evaluation, Performance and Technical Strengths

## 1. Evaluation Overview

The AI Product Recognition Engine is designed to identify retail products through deep visual feature extraction and similarity-based retrieval.

Unlike conventional classification systems that depend on a predefined set of output classes, this engine represents products as high-dimensional visual embeddings and retrieves matching candidates based on their visual similarity.

The evaluation focuses on measuring the engine's ability to retrieve the correct product from a collection of visually similar retail items.

The latest evaluation was conducted on the updated dataset containing:

| Dataset Property | Value |
|---|---:|
| Total Images | 1,513 |
| Unique Products | 900 |
| Feature Extractor | DINOv2 ViT-S/14 |
| Embedding Dimension | 384 |

## 2. Evaluation Methodology

Two retrieval evaluation protocols were used to assess the recognition engine.

### 2.1 Query–Gallery Evaluation

In this protocol, a product image is selected as the query, while the remaining eligible product images form the gallery.

The process consists of:

1. Selecting a query image.
2. Extracting its visual embedding using DINOv2.
3. Comparing the query embedding against gallery embeddings.
4. Computing cosine similarity scores.
5. Ranking candidate products according to their similarity.
6. Checking whether the correct product appears among the highest-ranked results.

This protocol evaluates how effectively the engine retrieves the correct product from a reference collection.

### 2.2 Leave-One-Out Evaluation

Leave-One-Out provides a complementary retrieval evaluation strategy.

Each eligible image is treated as an individual query and excluded from the gallery during its own evaluation.

The remaining images are used as the reference collection.

This prevents an image from being matched against itself and provides a more meaningful assessment of visual retrieval performance.

The evaluation uses the same embedding-based similarity retrieval approach and examines the ranking of the correct product among the retrieved candidates.

## 3. Evaluation Metrics

The engine is evaluated using Top-K retrieval accuracy.

- **Top-1 Accuracy:** Measures whether the correct product is ranked first.
- **Top-5 Accuracy:** Measures whether the correct product appears within the first five retrieved candidates.
- **Top-10 Accuracy:** Measures whether the correct product appears within the first ten candidates.

Top-K evaluation is particularly relevant to retrieval-based recognition systems because it measures not only the highest-ranked prediction but also the quality of the candidate retrieval process.

## 4. Latest Evaluation Results

The latest reported evaluation results on the updated dataset are:

| Metric | Accuracy |
|---|---:|
| Top-1 Accuracy | 76% |
| Top-5 Accuracy | 87% |

These results indicate that the correct product is retrieved as the first candidate in 76% of evaluated cases and appears within the five highest-ranked candidates in 87% of cases.

The difference between Top-1 and Top-5 also demonstrates the value of retrieving and ranking multiple candidates instead of relying exclusively on a single prediction.

## 5. Why This Architecture Is Powerful

### 5.1 Foundation-Model-Based Visual Representation

The system uses DINOv2 ViT-S/14 as its primary visual feature extractor.

DINOv2 provides rich visual representations learned through large-scale self-supervised training. Rather than relying only on manually designed image features, the engine uses deep visual representations to capture meaningful product characteristics.

This provides a strong foundation for comparing products through their visual appearance.

### 5.2 Embedding-Based Retrieval Instead of Fixed Classification

A major architectural advantage is the use of visual embeddings and similarity search instead of relying exclusively on a fixed softmax classification layer.

In a conventional classification pipeline, adding new product categories may require modifying the classifier and retraining or fine-tuning the model.

In an embedding-based retrieval architecture, new product references can potentially be added to the searchable gallery without retraining the feature extraction backbone, provided that the new products are properly indexed and the retrieval pipeline supports them.

This makes the architecture more flexible for retail environments where product catalogs change frequently.

### 5.3 High-Dimensional Visual Similarity Search

Each product is represented through a 384-dimensional feature vector.

These representations allow the system to compare products in a shared feature space using cosine similarity.

The retrieval engine then ranks candidate products based on their visual similarity rather than depending on exact pixel-level matching.

This is important because retail product images may differ in orientation, lighting, background, or camera perspective.

### 5.4 Multi-View Recognition and Verification

The architecture supports product analysis through multiple controlled camera views.

Using multiple visual perspectives provides additional information about a product and can help distinguish items that look similar from a single viewpoint.

Multi-view verification is an important part of the system's design because retail products may share packaging styles, colors, and visual patterns.

### 5.5 Separation Between Recognition and Product Information

The recognition engine identifies a product and maps the result to its SKU.

Product information is then retrieved from the connected database.

This separation between visual recognition and product information management makes the architecture modular and easier to extend.

For example, product prices, names, categories, and other attributes can be maintained in the database without embedding all this information directly into the recognition model.

## 6. Practical Significance

The architecture is intended for retail environments where fast and reliable product identification is important.

Potential applications include:

- Camera-based product recognition.
- Automated product identification without requiring barcode scanning for every recognition event.
- Visual product search.
- Smart shopping carts.
- Automated checkout systems.
- Retail inventory and product information integration.

The current implementation covers the visual recognition, retrieval, SKU identification, and database connectivity components. Full automated checkout and invoice generation remain future development stages.

## 7. Current Limitations and Future Evaluation

Although the reported results demonstrate promising retrieval performance, further evaluation is required before making claims about production-level reliability.

Future work should include:

- Testing under different lighting and camera conditions.
- Evaluating visually similar products and packaging variations.
- Measuring inference latency and retrieval speed.
- Conducting independent holdout evaluations.
- Reporting separate results for each evaluation protocol.
- Evaluating the impact of multi-view verification on final recognition accuracy.

## 8. Conclusion

The AI Product Recognition Engine demonstrates a retrieval-oriented approach to retail product recognition using deep visual representations.

By combining DINOv2 feature extraction, normalized visual embeddings, cosine similarity search, ranked candidate retrieval, multi-view verification, SKU mapping, and database integration, the system provides a modular alternative to conventional fixed-class product classification.

With a reported Top-1 accuracy of 76% and Top-5 accuracy of 87% on the updated 900-product dataset, the engine demonstrates promising capabilities for visual product retrieval and provides a foundation for further development toward automated retail systems.
