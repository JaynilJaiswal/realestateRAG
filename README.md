# Real Estate Analytics and AI Q\&A System

## 1\. Project Overview

This project provides an end-to-end workflow for analyzing a real estate dataset (`listings.csv`). It demonstrates a complete data science pipeline, including:

  * **Data Cleaning & EDA:** Robust preprocessing of raw data and exploratory analysis to uncover market trends in Albany.
  * **Predictive Modeling:** A Gradient Boosting regression model trained to predict listing prices and impute missing values.
  * **AI-Powered Q\&A:** A Retrieval-Augmented Generation (RAG) system that allows users to ask natural language questions about the listings. This system runs entirely on local, open-source models, ensuring data privacy and zero API costs.

## 2\. Setup and Installation

### Prerequisites

  * Python 3.8+
  * [Ollama](https://ollama.com/) installed and running.

### Step 1: Clone the Repository and Set Up a Virtual Environment

```bash
git clone <repository-url>
cd <repository-name>
python3 -m venv venv
source venv/bin/activate
```

### Step 2: Install Dependencies

Install all required Python packages using the `requirements.txt` file.

```bash
pip install -r requirements.txt
```

### Step 3: Set Up the Local LLM with Ollama

This project uses the `mistral:7b-instruct-q4_K_M` model served via Ollama.

1.  **Start the Ollama Application.**

2.  Pull the required model by running the following command in your terminal:

    ```bash
    ollama pull mistral:7b-instruct-q4_K_M
    ```

    This will download the model (approx. 4.1 GB). Once complete, Ollama will serve it locally at `http://localhost:11434`.

## 3\. How to Run

1.  **Ensure `listings.csv` is in the root directory.**

2.  **Activate the virtual environment:** `source venv/bin/activate`

3.  **Make sure the Ollama application is running.**

4.  **Launch Jupyter Notebook:**

    ```bash
    jupyter notebook
    ```

5.  Open the `real_estate_analysis.ipynb` file and run the cells sequentially from top to bottom.

## 4\. Architectural Decisions

  * **Vector Database:** **ChromaDB** was chosen for its ease of use, developer-friendly API, and built-in support for metadata storage. It is ideal for rapid prototyping and local deployment.
  * **Embedding Model:** **`sentence-transformers/all-MiniLM-L6-v2`** was selected for its excellent balance of performance and small footprint, allowing for fast embedding generation on a standard CPU.
  * **Generative LLM:** **`Mistral-7B`** was chosen as it is a top-performing open-source model in its size class, capable of high-quality instruction following for Q\&A tasks.
  * **LLM Serving:** **Ollama** was used to simplify the deployment and management of the local LLM, providing a stable, OpenAI-compatible API endpoint.

## 5\. Limitations and Assumptions

  * **Data Scope:** The analysis is limited to the provided `listings.csv` dataset for Albany, NY. The findings may not generalize to other locations or platforms.
  * **Model Performance:** The price prediction model is a baseline and could be improved with more advanced feature engineering and hyperparameter tuning.
  * **Local LLM Constraints:** The RAG system's performance (speed and quality of response) is dependent on the local machine's hardware (CPU/GPU and RAM). The 7B parameter model may be less fluent than larger, commercial models.