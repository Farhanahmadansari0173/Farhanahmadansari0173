<p align="center">
  <img src="assets/banner.svg" alt="Farhan Ahmad Ansari. B.Tech Artificial Intelligence, ZHCET, Aligarh Muslim University." width="100%">
</p>

<p align="center">
  <a href="#featured-projects">Projects</a> ·
  <a href="#other-projects">Other work</a> ·
  <a href="#skills">Skills</a> ·
  <a href="#education">Education</a> ·
  <a href="#contact">Contact</a>
</p>

I'm a third-year student of Artificial Intelligence at ZHCET, Aligarh Muslim University. My project work so far has centred on one question: can the reported results of a model be trusted? That has meant finding duplicate images that leak across train and test splits, comparing models under a single protocol, and measuring calibration.

<code>Machine learning</code> <code>Deep learning</code> <code>NLP</code> <code>Information retrieval</code> <code>Computer vision</code> <code>Data science</code>

<table>
  <tr>
    <td align="center" width="33%"><h3>68%</h3><sub>of original MRI test images had a duplicate in training</sub></td>
    <td align="center" width="33%"><h3>0.930</h3><sub>test accuracy, final DenseNet121 (328 images)</sub></td>
    <td align="center" width="33%"><h3>0.7171</h3><sub>NDCG@10, LambdaMART on Amazon ESCI</sub></td>
  </tr>
</table>

## Featured projects

<table>
  <tr><td>
    <sub><b>RESEARCH PROJECT</b> · Minor Project-I · supervised by Prof. Rashid Ali</sub>
    <h3><a href="https://github.com/Farhanahmadansari0173/Brain_Tumor_MRI_Classification">Brain Tumor Detection and Classification Using MRI Images</a></h3>
    <sub><b>A leakage-aware comparison of a custom CNN and transfer-learning models</b></sub>
    <p>A published study reports 98.5% accuracy on the Kaggle four-class brain MRI dataset. Checking the data first showed that 268 of the 394 images (68%) in the original test folder have an exact or near-duplicate in the training folder, so I rebuilt the evaluation.</p>
    <p align="center"><img src="assets/near-duplicates.jpg" alt="Pairs of near-duplicate brain MRI slices found across the dataset's original training and testing folders; two of the six pairs carry conflicting labels." width="560"><br><sub>The six most similar near-duplicate pairs spanning the original training and testing folders (not a random sample); two carry conflicting labels. Figure from my project report; images from the Kaggle Brain Tumor Classification (MRI) dataset by Bhuvaji et al.</sub></p>
    <p align="center"><img src="assets/protocol.svg" alt="Evaluation protocol in five steps: audit and deduplicate, group-aware nested splits, cross-validation, locked test set, calibration and Grad-CAM." width="560"></p>
    <ul>
      <li><b>Models.</b> A custom four-block CNN against ResNet50, VGG19, DenseNet121 and EfficientNetB0. ReLU and GELU were compared throughout the custom CNN, but only in the new classification head of the pretrained models.</li>
      <li><b>Result.</b> Pretrained models reached about 0.88–0.93 cross-validated accuracy; the custom CNN about 0.79 validation macro-F1. The final DenseNet121 (90:10 split) scored 0.930 test accuracy (95% CI 0.897–0.953) and 0.933 macro-F1 on 328 images. The paper's ranking was not reproduced, no ReLU vs GELU effect was found, and several architectures are statistically indistinguishable.</li>
      <li><b>Calibration and Grad-CAM.</b> The model is overconfident at 0.90–0.99 confidence (0.881 accuracy against 0.959 mean confidence). Grad-CAM was used for qualitative inspection only.</li>
      <li><b>Limits.</b> Single seeds, nested test sets, no patient IDs, and class-correlated file cues (a metadata-only random forest reaches 0.58 macro-F1). This is an educational prototype, not a clinically validated system.</li>
    </ul>
    <code>TensorFlow</code> <code>Keras</code> <code>scikit-learn</code> <code>SciPy</code> <code>Grad-CAM</code> <code>Cross-validation</code> <code>Calibration</code><br><br>
    <a href="https://github.com/Farhanahmadansari0173/Brain_Tumor_MRI_Classification"><b>View repository →</b></a>
  </td></tr>
  <tr><td>
    <sub><b>APPLIED ML</b> · learning to rank · pointwise regression vs LambdaMART</sub>
    <h3><a href="https://github.com/Farhanahmadansari0173/ML-Project">E-commerce Search Ranking on Amazon ESCI</a></h3>
    <p>A ranking pipeline on the small version of the ESCI shopping-queries dataset (US locale), built to test whether a listwise ranker beats a pointwise baseline on query–product relevance.</p>
    <ul>
      <li><b>Method.</b> Nine features per query–product pair: length features, Jaccard overlap, BM25, fuzzy string ratio, brand match and MiniLM embedding similarity. An XGBoost regressor (pointwise) against a LightGBM LambdaMART ranker, with queries kept together in cross-validation (3-fold GroupKFold).</li>
      <li><b>Result.</b> Test NDCG@10 of 0.7171 for LambdaMART against 0.7100 for XGBoost; 0.7120 in cross-validation for LambdaMART. This is a single run with my own NDCG implementation, so it is not comparable to published ESCI scores.</li>
      <li><b>Analysis.</b> SHAP plots for feature effects, and an error analysis of queries scoring NDCG 0, such as negation ("laptop not chromebook").</li>
    </ul>
    <code>Python</code> <code>LightGBM</code> <code>XGBoost</code> <code>Sentence Transformers</code> <code>BM25</code> <code>RapidFuzz</code> <code>SHAP</code><br><br>
    <a href="https://github.com/Farhanahmadansari0173/ML-Project"><b>View repository →</b></a>
  </td></tr>
</table>

## Other projects

<table>
  <tr><td width="50%" valign="top">
    <sub><b>EXERCISE</b> · simulated news data</sub><br>
    <b><a href="https://github.com/Farhanahmadansari0173/Deep_Learning_Project">Financial forecasting with FinBERT and LSTM</a></b><br>
    <sub>A PyTorch LSTM over 10-day windows of AAPL close, volume and daily sentiment. The headlines are <b>simulated</b> (random picks from a fixed list), so the sentiment feature carries no real market information, and there is no naive baseline. A pipeline exercise, not a forecasting result.</sub><br><br>
    <code>PyTorch</code> <code>Transformers</code> <code>FinBERT</code> <code>yfinance</code>
  </td><td width="50%" valign="top">
    <sub><b>EXERCISE</b> · synthetic data</sub><br>
    <b><a href="https://github.com/Farhanahmadansari0173/Data_Science_Project">Retail analytics</a></b><br>
    <sub>RFM analysis, K-Means, PCA, cohort retention and bootstrap confidence intervals on <b>synthetic</b> e-commerce data. The A/B lift it reports follows from parameters set in the data generator, so it demonstrates the methods, not a finding.</sub><br><br>
    <code>pandas</code> <code>scikit-learn</code> <code>SciPy</code> <code>K-Means</code> <code>PCA</code>
  </td></tr>
</table>

## Skills

<table>
  <tr><td width="28%"><b>Languages</b></td><td><code>Python</code> <code>C</code> <code>C++</code> (C and C++ from coursework)</td></tr>
  <tr><td><b>ML and deep learning</b></td><td><code>PyTorch</code> <code>TensorFlow</code> <code>Keras</code> <code>scikit-learn</code> <code>XGBoost</code> <code>LightGBM</code></td></tr>
  <tr><td><b>NLP and retrieval</b></td><td><code>Transformers</code> <code>Sentence Transformers</code> <code>BM25</code> <code>RapidFuzz</code></td></tr>
  <tr><td><b>Data and analysis</b></td><td><code>NumPy</code> <code>pandas</code> <code>SciPy</code> <code>Matplotlib</code> <code>Seaborn</code></td></tr>
  <tr><td><b>Model evaluation</b></td><td><code>Group-aware k-fold</code> <code>Bootstrap intervals</code> <code>Calibration (ECE)</code> <code>SHAP</code> <code>Grad-CAM</code></td></tr>
  <tr><td><b>Tools</b></td><td><code>Git</code> <code>GitHub</code> <code>Jupyter</code></td></tr>
</table>

## Education

<table>
  <tr><td>
    <b>B.Tech, Artificial Intelligence</b><br>
    Interdisciplinary Centre for Artificial Intelligence, ZHCET, Aligarh Muslim University<br>
    <sub>2024 – May 2028 (expected) · CPI 8.705 / 10 after four semesters</sub>
    <details>
      <summary>Relevant coursework</summary>
      Introduction to AI · Principles of Machine Learning · Higher and Applied Mathematics · Discrete Structures · Data Structures and Algorithms · Design and Analysis of Algorithms · Database Management Systems · AI Tools and Techniques · Digital Signal Processing · AI Lab
    </details>
  </td></tr>
</table>

## Contact

<a href="https://www.linkedin.com/in/farhan-ahmad-ansari/"><b>LinkedIn</b></a> · <a href="https://github.com/Farhanahmadansari0173"><b>GitHub</b></a>
