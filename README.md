# Real-Time-Fraud-Detection-System
This is an excellent project, and a detailed README is crucial for showcasing its complexity and the smart architectural adaptations made for the Colab environment\!

Here is an in-depth README file in standard GitHub Markdown format, covering all the key sections of your project.

-----

````markdown
# 🚨 Real-Time Fraud Detection System (Adapted for Google Colab)

## 🎯 Project Overview

This project implements a simplified, end-to-end (E2E) real-time stream processing pipeline for detecting financial fraud. The architecture uses **PySpark Structured Streaming** to ingest a simulated stream of transactions, applies a pre-trained **Scikit-learn Random Forest Classifier** for real-time inference, and logs high-confidence fraud alerts.

The system is strategically adapted to run entirely within a single-machine Google Colab environment, simulating the functionality of a distributed system that would typically rely on Kafka and a multi-node Spark cluster.

### 🏗️ Adapted Architecture Diagram

The real-world architecture is streamlined to fit the Colab environment.

| Component | Real-World Role | Colab Adaptation |
| :--- | :--- | :--- |
| **Data Ingestion** | Kafka Cluster | PySpark `rate` Source (In-memory stream generator) |
| **Stream Processing** | Spark Streaming Cluster | PySpark Structured Streaming (`local[*]`) |
| **Feature Store/ML** | Feature Store + ML Service | Pre-trained `joblib` model loaded into the Spark Driver (UDF) |
| **Alerting/Dashboard** | FastAPI/Power BI | Logging mechanism via `foreachBatch` and final Matplotlib Visualization |



---

## ⚙️ Core Technologies

* **PySpark (Structured Streaming):** Used for micro-batch processing, stream definition, and applying the prediction logic.
* **Scikit-learn/Random Forest:** The core machine learning model used for classification.
* **Pandas/Numpy:** Used within the Spark UDF for efficient feature engineering and model inference on micro-batches.
* **Joblib:** Used to serialize and de-serialize the trained ML model.

---

## 💻 Setup and Execution (Google Colab)

The entire project is structured into two sequential Colab cells for a streamlined demonstration.

### Cell 1: Setup, Data Preparation, and Model Training

This cell installs necessary dependencies, simulates a large, imbalanced financial dataset, performs basic feature engineering (e.g., log transformation, velocity placeholder), and trains and saves the Random Forest model.

**Key Actions:**
1.  Installs Java, PySpark, Scikit-learn, etc.
2.  Generates `100,000` simulated transactions.
3.  Trains a `RandomForestClassifier` using `class_weight='balanced'` to handle the severe class imbalance typical of fraud data.
4.  Saves the trained model to disk (`fraud_detection_rf_model.joblib`).

### Cell 2: Real-Time Streaming and Prediction

This cell initializes the Spark Session, defines the core streaming logic, runs the simulation, and presents the results.

**Key Actions:**
1.  **Spark Session Initialization:** Starts Spark in local mode (`local[*]`).
2.  **`predict_fraud` Function (The UDF):** This is the core logic applied to every micro-batch:
    * Converts the Spark DataFrame batch to a Pandas DataFrame.
    * Re-calculates required features (`amount_log`, `velocity_7d`).
    * Applies the pre-loaded Scikit-learn model (`loaded_model.predict_proba`).
    * Logs alerts for transactions with a high fraud probability ($\text{score} > 0.8$).
    * Collects alerts into a global list for final analysis.
3.  **Stream Definition:** Reads from the `rate` source, which continuously generates records (simulating Kafka).
4.  **Execution:** The stream runs for a set duration (`60` seconds) using the `foreachBatch` operator, which is crucial for applying complex, non-Spark-native functions like the Sklearn model.
5.  **Monitoring Simulation:** After the stream stops, it visualizes the overall model performance using Matplotlib/Seaborn on the held-out test set, showing the score distribution for fraudulent vs. valid transactions.

---

## 🔬 Feature Engineering Highlight

In a real-time environment, features like transaction velocity (e.g., "count of transactions in the last 5 minutes") are complex to compute accurately and efficiently.

* **Training Phase:** A placeholder column (`velocity_7d`) was computed using a simplistic rolling count on the static training data.
* **Streaming Phase:** Due to the single-node limitation, the streaming processor uses a **simulated, random velocity** feature placeholder.
    > 💡 **Real-World Implementation:** In a full-scale system, the `predict_fraud` UDF would query a low-latency Feature Store (like Redis or DynamoDB) using the `user_id` to fetch the pre-aggregated velocity features for the specific time window.

---

## 🛑 Important Adaptations for Colab

* **Kafka Bypass:** The use of `spark.readStream.format("rate")` is the direct substitute for a continuous Kafka feed.
* **Model Deployment:** The model is not deployed as a separate microservice (like FastAPI); instead, it is loaded directly into the Spark Driver's memory and called via a Python function within the `foreachBatch` operation.
* **Alerting:** Instead of pushing to a downstream database, alerts are collected into a Python **global list** (`GLOBAL_FRAUD_ALERTS`) within the notebook's execution scope for final display and count.

---

## 📈 Results and Analysis

The final output of Cell 2 provides two key insights:

1.  **Real-Time Alerts Log:** Displays the live output showing transactions flagged by the `predict_fraud` function, demonstrating the system's real-time capability.
    
    *Example Output Snippet:*
    ```
    🚨 **FRAUD ALERT - BATCH 5** 🚨
    user_id | transaction_amount | prediction_score
    --------------------------------------------------
    1234    | 987.45             | 0.852
    4567    | 34.01              | 0.811
    ```

2.  **Prediction Score Distribution Plot:** A histogram visualizing the separation between the scores of known fraudulent transactions and valid transactions, confirming that the trained model is able to assign high probability scores ($\geq 0.8$) to the true positive fraud cases.
````
