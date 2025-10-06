# ChnSentiCorp Label Noise Analysis

**[🇨🇳 For Chinese README, please click here](./README_zh.md)**

---

### Abstract
ChnSentiCorp is a foundational and widely-used public benchmark dataset for Chinese sentiment analysis. While valuable, like many real-world datasets, it contains instances of label noise—samples where the provided label contradicts the actual sentiment of the text. This repository documents a set of 39 high-confidence labeling errors discovered within the official `train.tsv` file. Our goal is to raise awareness of these data quality issues and provide a resource for researchers who wish to train more robust models by either cleaning the dataset or employing noise-aware learning techniques.

---

## 1. Introduction

High-quality data is the cornerstone of reliable machine learning models. In the field of Natural Language Processing (NLP), benchmark datasets serve as a common ground for evaluating model performance. ChnSentiCorp, comprising online reviews, has been instrumental in advancing Chinese sentiment analysis research.

However, during our analysis, we identified significant label noise in the training set. These are not ambiguous cases but clear-cut examples where the sentiment is opposite to the assigned label. Such noise can mislead model training, leading to suboptimal performance and unreliable evaluation metrics. This repository provides a detailed list of these identified errors to benefit the wider research community.

## 2. Dataset Description

The ChnSentiCorp dataset consists of reviews for various product categories like hotels, books, and electronics. The task is binary sentiment classification.

-   **Label `1`**: Represents a **Positive** sentiment.
-   **Label `0`**: Represents a **Negative** sentiment.

## 3. Identified Labeling Issues

We provide concrete examples of two primary types of labeling errors found in `train.tsv`.

### 3.1 Type 1: Positive Text Mislabeled as Negative (Original Label: 0)

These are texts with explicitly positive sentiment that were incorrectly labeled as negative.

**Example:**

| Original Label | Correct Label | Text (Translated for clarity) |
| :---: | :---: | :--- |
| **0 (Negative)** | **1 (Positive)** | `随着孩子的长大，这本书居然成了孩子的最爱（1岁7个月），连着2个多月，睡前必要这本书。...当我说大卫的妈妈说“我爱你的时候”，宝贝女儿也抬头等我说“我爱你”` <br><br> (*As my child grew, this book surprisingly became their favorite (1 year 7 months old). For over 2 months, it has been a must-read before bed... When I say David's mom says "I love you," my darling daughter also looks up waiting for me to say "I love you."*) |

**Analysis:** The text expresses strong positive emotions through phrases like "孩子的最爱" (child's favorite) and describes a heartwarming personal experience. The original label `0` is a clear error.

### 3.2 Type 2: Negative Text Mislabeled as Positive (Original Label: 1)

These are texts with explicitly negative sentiment (e.g., complaints, disappointments) that were incorrectly labeled as positive.

**Example:**

| Original Label | Correct Label | Text (Translated for clarity) |
| :---: | :---: | :--- |
| **1 (Positive)** | **0 (Negative)** | `通过携程预定该酒店...简直很气人！...酒店也太不负责了，为了自己的入住率就随意取消客人的预定。一点都不配万丽的作风和职业道德。...这点很不方便的...` <br><br> (*I booked this hotel via Ctrip... It's simply infuriating! ... The hotel is so irresponsible, randomly canceling a customer's reservation just for their own occupancy rate. This doesn't match the professionalism and ethics of a Renaissance hotel at all... This part is very inconvenient...*) |

**Analysis:** The text is a complaint, containing strong negative phrases like "简直很气人" (simply infuriating), "太不负责了" (so irresponsible), and "很不方便" (very inconvenient). The original label `1` is a clear error.

## 4. Repository Contents

This repository is organized as follows:

*   **`data/train.tsv`**: The original, unmodified training file from the ChnSentiCorp dataset. This is provided for reference and direct comparison.
*   **`data/chnsenticorp_label_issues.csv`**: A curated CSV file detailing the 39 identified labeling errors. It contains the following columns:
    *   `评论文本 (Text)`: The original Chinese text.
    *   `ChnSentiCorp原始标签 (Original Label)`: The incorrect label from `train.tsv`.
    *   `修正后标签 (Correct Label)`: The corrected sentiment label.
    *   `错误分析 (Error Analysis)`: A brief explanation of why the original label is incorrect.

## 5. Usage and Implications

Researchers can use the `chnsenticorp_label_issues.csv` file in several ways:

1.  **Data Cleaning**: Correct the labels in `train.tsv` before training a model to potentially improve performance and generalization.
2.  **Robustness Analysis**: Use the noisy samples as a specific test set to evaluate a model's robustness against label noise.
3.  **Future Research**: Serve as a basis for developing algorithms that can automatically detect or be robust to label noise in text data.

We hope this resource encourages a greater focus on data quality within the NLP community and leads to more accurate and reliable sentiment analysis models.# ChnSentiCorp-Label-Noise-Analysis
