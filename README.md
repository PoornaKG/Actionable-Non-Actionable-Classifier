Actionable vs Non-Actionable Social Media Post Classification

Project Overview

This project uses Deep Learning and Natural Language Processing (NLP) to classify social media posts into two categories: Actionable and Non-Actionable.

Social media platforms contain a large number of posts, feedback messages, complaints, and suggestions. Identifying posts that require attention can help organizations understand user problems and prioritize important feedback.

The goal of this project is to build a text classification model that analyzes a social media post and predicts whether it contains actionable information.

Project Objective

The main objectives are:

- Classify social media posts into Actionable and Non-Actionable categories.
- Apply text preprocessing techniques to clean input text.
- Convert textual data into numerical features using TF-IDF.
- Build and train an LSTM-based deep learning model.
- Evaluate model performance using accuracy, a confusion matrix, and a classification report.
- Provide a simple Gradio interface where users can enter a post and receive a prediction.

Dataset Description

The dataset contains 1,200 records of social media posts with corresponding class labels.

The classification labels are:

| Label | Category | Description |
| 0 | Non-Actionable | Posts that do not contain a specific issue, request, or action requiring attention. |
| 1 | Actionable | Posts that communicate an issue, problem, request, or feedback that may require attention. |

Note: The dataset contains repeated post texts, so the number of unique posts is smaller than the total number of records.

Technologies Used

- Python
- Deep Learning
- Natural Language Processing (NLP)
- TensorFlow / Keras
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- Gradio
- Jupyter Notebook

Project Workflow

1. Data Loading

The dataset is loaded using Pandas. The text posts and their corresponding labels are identified for model training.

2. Text Preprocessing

The text data is cleaned using regular expressions and basic text-cleaning operations.

This step helps remove unnecessary characters and prepares the posts for feature extraction.

3. Feature Extraction using TF-IDF

TF-IDF (Term Frequency–Inverse Document Frequency) converts text into numerical features.

It helps the model represent text based on the importance of words within the dataset.

4. Train-Test Split

The dataset is divided into training and testing sets using an 80:20 split.

The training data is used to train the model, while the testing data is used to evaluate its performance.

5. LSTM Model Development

An LSTM (Long Short-Term Memory) neural network is used for binary text classification.

The model architecture includes:

- Input layer
- LSTM layer with 64 units
- Dropout layer with a dropout rate of 0.3
- Dense output layer with sigmoid activation

The model is compiled using the Adam optimizer and binary cross-entropy loss function.

6. Model Training

The model is trained using the training dataset for 10 epochs.

During training, the model learns patterns from the numerical text features to distinguish between the two categories.

7. Model Evaluation

The trained model is evaluated using the testing dataset.

The evaluation includes:

- Accuracy
- Confusion Matrix
- Precision
- Recall
- F1-score

The initial model achieved 66.25% test accuracy.

8. Prediction

Users can enter a new social media post to obtain a prediction.

The model returns a prediction score and classifies the post as either:

- ACTIONABLE
- NON-ACTIONABLE

9. Gradio Interface

A simple Gradio interface allows users to enter a social media post and view the model's prediction without manually executing the prediction code.

Model Architecture

Input Text  
↓  
Text Cleaning  
↓  
TF-IDF Feature Extraction  
↓  
LSTM Layer (64 Units)  
↓  
Dropout Layer (0.3)  
↓  
Dense Layer (Sigmoid Activation)  
↓  
Classification Output

Example Prediction

Input:

"The application keeps crashing whenever I try to log in."

Output:

- Prediction Score: 0.7238
- Predicted Category: ACTIONABLE

The prediction score is the model's output score and should not be interpreted as a calibrated probability.

## How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Actionable-Non-Actionable-Classifier.git
```

### Step 2: Navigate to the Project Folder

```bash
cd Actionable-Non-Actionable-Classifier
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Open the Jupyter Notebook

```bash
jupyter notebook
```

Open the `Actionable_vs_Non-Actionable_Social_Media_Posts.ipynb` notebook and execute the cells in order.

Step 5: Launch the Gradio Interface

Run the Gradio interface cell in the notebook after completing model training and initializing the required preprocessing and model variables.

Future Improvements

- Increase the dataset size and diversity.
- Reduce duplicate records and improve data quality.
- Explore word embeddings for better text representation.
- Implement a more suitable sequence-based LSTM input pipeline.
- Experiment with advanced deep learning architectures such as BiLSTM and BERT.
- Improve model performance through hyperparameter tuning.
- Deploy the application as a web-based interface.

Learning Outcomes

Through this project, I explored:

- Natural Language Processing fundamentals.
- Text preprocessing and feature extraction.
- TF-IDF representation.
- LSTM-based neural network development.
- Model training and evaluation.
- Binary text classification.
- Building an interactive prediction interface using Gradio.

Author

Poorna Devi K G
GitHub: https://github.com/PoornaKG
