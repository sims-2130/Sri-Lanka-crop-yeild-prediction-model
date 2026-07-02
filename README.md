# Sri-Lanka-crop-yeild-prediction-model
Built an end-to-end Scikit-learn regression pipeline in Google Colab to predict agricultural crop yields from environmental data. Engineered a ColumnTransformer to handle numeric scaling and categorical text encoding automatically. Trained a Random Forest Regressor that achieved a 98.75% R² score and conducted feature importance analysis.
# Sri Lanka Crop Yield Prediction Pipeline
An end-to-end machine learning regression pipeline built using **Scikit-learn** and **Pandas** to predict regional agricultural crop yields based on environmental, climatic, and seasonal inputs. 

This project achieves a **98.75% $R^2$ accuracy score** on unseen evaluation data and utilizes a production-ready, reproducible pipeline architecture.

---

##  Key Features

* **Automated Data Streaming:** Integrated the Kaggle API directly within a Google Colab environment for seamless dataset downloads and extractions.
* **Production-Grade Preprocessing:** Built a structured Scikit-learn `ColumnTransformer` pipeline that applies `StandardScaler` to handle environmental metrics and `OneHotEncoder` to vectorize geographic locations and crop varieties.
* **Robust Modeling:** Utilized an optimized `RandomForestRegressor` ensemble to successfully capture non-linear interactions between weather patterns and target harvest yields.
* **Model Interpretability:** Implemented an internal feature importance analysis to map and visualize exactly which inputs drive the model's predictive decisions.

---

##  Evaluation Metrics

The architecture was evaluated using a strict 80/20 train/test split on unseen data, yielding the following results:

* **$R^2$ Score (Coefficient of Determination):** 0.9875 (Explains 98.75% of the data variance)
* **Mean Absolute Error (MAE):** Low average absolute deviation across predictions
* **Root Mean Squared Error (RMSE):** Optimized to penalize extreme prediction errors

---

##  Tech Stack & Libraries

* **Development Environment:** Google Colab / Jupyter Notebooks
* **Data Manipulation:** Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-learn (`Pipeline`, `ColumnTransformer`, `RandomForestRegressor`)


