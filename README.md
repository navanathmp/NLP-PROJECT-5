# Social Media Comment Analysis using NLP

An end-to-end Natural Language Processing (NLP) pipeline designed to analyze customer feedback, track public sentiment, and extract trending topics from unstructured social media text without the need for labeled training datasets.

## 📌 Features & Architecture
The project is built around an unsupervised and lexicon-based approach, following these core phases:

* **Text Preprocessing:** Cleaning raw social media text using RegEx (removing URLs, handles, and excessive spacing) while preserving sentiment-heavy markers like emojis.
* **Sentiment Analysis:** Utilizing the pre-trained **VADER** lexicon to calculate compound polarity scores and classify comments as Positive, Negative, or Neutral.
* **Topic Modeling:** Employing **Latent Dirichlet Allocation (LDA)** via Scikit-Learn to automatically cluster terms into trending discussion topics.
* **Data Visualization:** Generating graphical distributions of overall public opinion and compiling thematic Word Clouds.

## 🛠️ Tech Stack
* **Language:** Python
* **NLP & Analytics:** NLTK (VADER), Scikit-Learn (LDA), Pandas
* **Visualization:** Matplotlib, Seaborn, WordCloud
* **Environment:** Google Colab / Jupyter Notebook

## 🚀 How to Run
1. Clone this repository or download the `.ipynb` file.
2. Open the file in Google Colab or your local Jupyter Notebook environment.
3. Run the cells sequentially to see the pipeline process the mock social media text stream and output data visualizations.
