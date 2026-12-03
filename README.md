# Farhan Ahmad Ansari

I'm a third-year B.Tech student in Artificial Intelligence at the Zakir Husain College of Engineering and Technology (ZHCET), Aligarh Muslim University. I'm interested in machine learning, NLP, information retrieval and computer vision, and most of my project work so far has been about evaluating models carefully rather than just training them.

## Education

**B.Tech, Artificial Intelligence**
Interdisciplinary Centre for Artificial Intelligence, ZHCET, Aligarh Muslim University
July 2024 – May 2028 (expected) · CPI 8.705 / 10 after four semesters

Relevant coursework: Introduction to AI, Principles of Machine Learning, Higher and Applied Mathematics, Discrete Structures, Data Structures and Algorithms, Design and Analysis of Algorithms, Database Management Systems, AI Tools and Techniques, Digital Signal Processing, AI Lab.

## Projects

### [Brain tumor MRI classification: a leakage-aware comparison](https://github.com/Farhanahmadansari0173/Brain_Tumor_MRI_Classification)
Minor Project-I, supervised by Prof. Rashid Ali.

A recent paper reports 98.5% accuracy on the Kaggle four-class brain MRI dataset. When I checked the data, 268 of the 394 images in the original test folder (68%) had an exact or near-duplicate in the training folder. I removed 394 pixel-identical copies, grouped near-duplicates (2,870 images in 2,095 groups) and built nested, group-aware splits at roughly 70:30, 80:20 and 90:10. I then compared a custom four-block CNN with ImageNet-pretrained ResNet50, VGG19, DenseNet121 and EfficientNetB0, with ReLU and GELU variants, using cross-validation and selection rules saved before any test evaluation.

- The pretrained models reached about 0.88–0.93 cross-validated accuracy. The custom CNN reached about 0.79 validation macro-F1. The paper's ranking was not reproduced.
- Final model: DenseNet121, 90:10 split, 0.930 test accuracy (95% CI 0.897–0.953) and 0.933 macro-F1 on 328 images. Several architectures are statistically indistinguishable, and I found no ReLU vs GELU effect.
- The model is overconfident in the 0.90–0.99 confidence range (0.881 accuracy against 0.959 mean confidence). Grad-CAM was used for qualitative inspection only.
- Limitations: single seeds, nested test sets, no patient IDs in the dataset, and class-correlated file cues. A metadata-only random forest reaches 0.58 macro-F1.

This is an educational research prototype, not a clinically validated diagnostic system.
*TensorFlow/Keras, scikit-learn, SciPy, NumPy, Grad-CAM*

### [E-commerce search ranking on Amazon ESCI](https://github.com/Farhanahmadansari0173/ML-Project)
A learning-to-rank pipeline on the small version of the ESCI shopping-queries dataset (US locale). Each query–product pair has nine features: length features, Jaccard overlap, BM25, fuzzy string ratio, brand match and MiniLM embedding similarity. I compared a pointwise XGBoost regressor with a LightGBM LambdaMART ranker.

- Test NDCG@10: 0.7171 (LambdaMART) vs 0.7100 (XGBoost). This is a single run using my own NDCG implementation, so it isn't comparable to published ESCI scores.
- 3-fold GroupKFold by query for LambdaMART: 0.7120.
- SHAP plots and an error analysis of queries with NDCG 0, such as negation ("laptop not chromebook").

*Python, LightGBM, XGBoost, Sentence Transformers, rank_bm25, RapidFuzz, SHAP*

### Smaller exercises
- **[Financial forecasting with FinBERT + LSTM](https://github.com/Farhanahmadansari0173/Deep_Learning_Project):** a PyTorch LSTM on 10-day windows of AAPL close, volume and daily sentiment. The headlines are simulated (random picks from a fixed list), so the sentiment feature carries no real market information, and I didn't compare against a naive baseline. I treat it as a pipeline exercise, not a forecasting result.
- **[Retail analytics](https://github.com/Farhanahmadansari0173/Data_Science_Project):** RFM analysis, K-Means, PCA, cohort retention and bootstrap confidence intervals on synthetic e-commerce data. The A/B lift it reports comes from parameters I set in the data generator.

## Skills

- **Languages:** Python; C and C++ (coursework)
- **ML / DL:** PyTorch, TensorFlow/Keras, scikit-learn, XGBoost, LightGBM
- **NLP / retrieval:** Hugging Face Transformers, Sentence Transformers, BM25, RapidFuzz
- **Data and statistics:** pandas, NumPy, SciPy, bootstrapping, confidence intervals, calibration (ECE)
- **Explainability and tools:** SHAP, Grad-CAM, Matplotlib, Seaborn, Git, Jupyter

## Contact

[LinkedIn](https://www.linkedin.com/in/farhan-ahmad-ansari/)
