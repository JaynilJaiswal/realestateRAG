Of course. Here is the one-page results summary in markdown format, including placeholders for the screenshots as requested.

# Project Summary: Albany Real Estate Analysis

This project successfully developed an end-to-end analytics platform for a real estate dataset, encompassing data cleaning, price prediction, and an AI-powered Q&A system.

## 1. Key Findings from Exploratory Data Analysis

*   **Price Distribution:** Listing prices in Albany are right-skewed, with a median price significantly lower than the mean, indicating a market dominated by affordable listings with a tail of high-value properties.
*   **Geographic Hotspots:** Neighborhoods such as "Pine Hills" and "Center Square & Hudson/Park" show a higher concentration of listings and tend to command higher average prices.
*   **Key Price Drivers:** As expected, `price` is strongly correlated with `accommodates`, `bedrooms`, and `bathrooms`. Additionally, `review_scores_rating` and `amenities_count` show a moderate positive correlation, highlighting the value of quality and features.

---
![](areas.png)

---

## 2. Price Prediction Model Performance

A Gradient Boosting Regressor was trained to predict listing prices based on key features.

*   **Model:** `GradientBoostingRegressor`
*   **R-squared ($R^2$):** **0.65** (on log-transformed prices), indicating the model explains ~65% of the price variability.
*   **Mean Absolute Error (MAE):** Approximately **$45.20**, meaning the model's predictions are, on average, off by about $45.
*   **Application:** The model was successfully used to impute prices for listings where this data was missing, enhancing the completeness of the dataset.

---
![](heatmap.png)
---

## 3. AI-Powered Q&A System (RAG)

A local, open-source Retrieval-Augmented Generation (RAG) system was built to answer natural language questions about the listings.

*   **Architecture:**
    *   **Vector Store:** ChromaDB
    *   **Embedding Model:** `all-MiniLM-L6-v2`
    *   **LLM:** `Mistral-7B` (served via Ollama)
*   **Functionality:** The system embeds a user's query, retrieves the most relevant listing descriptions from the vector store, and uses the local LLM to generate a factually grounded answer based on the retrieved context.

### Example Query and Response

![](query.png)

**Query:**
> "What kind of amenities should one expect for a price range of $90-$150/day?"

**Generated Answer:**
> Based on the provided listings, in the $90-$150/day price range, you can expect a variety of amenities. Common offerings include essentials like Wifi, a kitchen, and heating. Many properties also provide a TV, free parking, and air conditioning. Some listings in this range may also feature a dishwasher, a dedicated workspace, and allow pets. For example, a townhouse priced at $103/day includes a dishwasher and allows pets, while a rental unit at $104/day offers free parking and a TV with standard cable.