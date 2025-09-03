flowchart TD
    A[Understand Problem<br/>(Classification / Regression)] --> B[Explore Data<br/>(Pandas, Missing Values, Stats, Visualizations)]
    B --> C[Data Cleaning]
    C --> D[Feature Engineering<br/>(Create / Transform Features)]
    D --> E[Split Data<br/>(Train/Test)]
    E --> F[Model Building<br/>(Scikit-learn)]
    F --> G[Train Model<br/>(Training Set)]
    G --> H[Evaluate Model<br/>(Accuracy, Precision, Recall, AUC-ROC)]
    H --> I[Iterate<br/>(Algorithms, Hyperparameters, Features)]
