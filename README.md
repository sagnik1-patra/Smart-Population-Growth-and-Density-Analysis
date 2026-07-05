# Smart Population Growth and Density Analysis using PSO


## 📌 Project Overview

The **Smart Population Growth and Density Analysis** project is a machine learning-based system designed to analyze **state/UT population, decadal growth rate, and population density** in order to estimate a **Resource Pressure Index (RPI)**. This index helps identify regions that may require more attention in terms of **infrastructure, housing, healthcare, transport, and public services**.

The project uses multiple machine learning regression models and applies **Particle Swarm Optimization (PSO)** to optimize the hyperparameters of a **Random Forest Regressor** for better predictive performance.

---

## 🎯 Objective

The main goals of this project are:

- Analyze **population growth and density trends** across Indian States and Union Territories
- Create a **Resource Pressure Index** based on demographic indicators
- Train multiple regression models to predict this pressure index
- Use **PSO** to optimize Random Forest hyperparameters
- Compare model performance visually and numerically
- Save trained models, predictions, metrics, and graphs for further analysis

---

## 🗂 Dataset

**Dataset used:** `Table_2A_State_Uts.csv`

### Input Features
The project automatically detects and uses the following columns from the dataset:

- **State / Union Territory**
- **Population 2011**
- **Decadal Population Growth Rate (2001–2011)**
- **Population Density (per sq. km) – 2011**

### Target Variable
A custom target variable called **Resource Pressure Index (RPI)** is created using:

- Population contribution → **40%**
- Growth rate contribution → **30%**
- Density contribution → **30%**

![Model Comparison](comparison_graph.png)

Formula used:

```python
Resource_Pressure_Index = (
    (Population / max(Population)) * 40 +
    (Growth Rate / max(Growth Rate)) * 30 +
    (Density / max(Density)) * 30
)
⚙️ Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
TensorFlow / Keras
JSON / YAML / Pickle
🧠 Machine Learning Models Used

The project trains and compares the following models:

Linear Regression
Decision Tree Regressor
Random Forest Regressor
Gradient Boosting Regressor
PSO-Optimized Random Forest Regressor

Additionally, a Deep Learning Regression Model is trained and saved in .h5 format.

🚀 Optimization Technique Used
Particle Swarm Optimization (PSO)

PSO is used to optimize the hyperparameters of the Random Forest Regressor.

Hyperparameters optimized:
n_estimators
max_depth
min_samples_split
min_samples_leaf

The PSO algorithm searches for the best combination of these parameters by maximizing the R² Score on the test set.

📊 Outputs Generated

The project saves all outputs with the prefix pso_.

1. Model Files
pso_population_best_model.pkl → Best trained ML model
pso_population_dl_model.h5 → Deep learning model
pso_population_dl_scaler.pkl → Scaler used for deep learning model
2. Configuration / Metadata Files
pso_population_results.json
pso_population_config.yaml
3. CSV Files
pso_result_metrics.csv → Performance metrics of all models
pso_prediction_results.csv → Actual vs predicted values
pso_processed_population_data.csv → Final processed dataset with target column
pso_convergence_results.csv → PSO convergence data
4. Graphs
pso_accuracy_graph.png
pso_heatmap.png
pso_comparison_graph.png
pso_result_graph.png
pso_prediction_graph.png
pso_resource_pressure_graph.png
pso_convergence_graph.png
pso_dl_loss_graph.png
📈 Visualizations Included
1. Accuracy Graph

Shows the accuracy percentage (derived from R² score) of all trained models.

2. Heatmap

Displays the correlation between:

Population
Growth rate
Density
Resource Pressure Index
3. Comparison Graph

Compares model performance using:

R² Score
MAE
RMSE
4. Result Graph

Shows RMSE comparison of all models.

5. Prediction Graph

Plots actual vs predicted values for the best-performing model.

6. Resource Pressure Graph

Shows the Top 15 States/UTs with the highest Resource Pressure Index.

7. PSO Convergence Graph

Displays how the best R² score improves over PSO iterations.

8. Deep Learning Loss Graph

Shows training loss and validation loss across epochs.

🧪 Evaluation Metrics Used

The following regression metrics are used:

R² Score
Accuracy Percentage = R² Score × 100
MAE → Mean Absolute Error
MSE → Mean Squared Error
RMSE → Root Mean Squared Error
📁 Project Structure
Smart Population Growth and Density Analysis/
│
├── Table_2A_State_Uts.csv
├── pso_population_best_model.pkl
├── pso_population_dl_model.h5
├── pso_population_dl_scaler.pkl
├── pso_population_results.json
├── pso_population_config.yaml
├── pso_result_metrics.csv
├── pso_prediction_results.csv
├── pso_processed_population_data.csv
├── pso_convergence_results.csv
│
├── pso_accuracy_graph.png
├── pso_heatmap.png
├── pso_comparison_graph.png
├── pso_result_graph.png
├── pso_prediction_graph.png
├── pso_resource_pressure_graph.png
├── pso_convergence_graph.png
├── pso_dl_loss_graph.png
│
└── README.md
▶️ How to Run the Project
Step 1: Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn tensorflow pyyaml
Step 2: Place the dataset in the project folder

Make sure the dataset exists at:

C:\Users\NXTWAVE\Downloads\Smart Population Growth and Density Analysis\Table_2A_State_Uts.csv
Step 3: Run the Python script

Run the PSO project script in Jupyter Notebook or Python:

python your_script_name.py
🧾 Sample Output
Example prediction:
Sample Prediction:
Predicted Resource Pressure Index: 47.82
Example metrics:
Model	R2 Score	MAE	RMSE
Linear Regression	0.91	2.10	2.78
Decision Tree	0.88	2.56	3.11
Random Forest	0.94	1.74	2.29
Gradient Boosting	0.95	1.61	2.08
PSO Random Forest	0.96	1.49	1.92

The above values are illustrative. Actual values depend on the dataset and training split.

🌍 Real-World Use Cases

This project can be useful for:

Government planning departments
Urban development authorities
Infrastructure and housing boards
Public transport and road planning
Healthcare resource allocation
Smart city planning systems
Population-based policy analysis
🔮 Future Enhancements

Possible improvements for the project:

Add classification of states into Low / Medium / High pressure directly using ML
Include more census or economic features such as literacy, urbanization, unemployment, etc.
Build an interactive dashboard using Streamlit or Flask
Add geospatial state-wise visualization on a map
Compare AIS, CSA, and PSO optimization methods in one combined project
Deploy the model as a web application
👨‍💻 Author

Sagnik Patra

📜 License

This project is for academic, research, and educational purposes.
