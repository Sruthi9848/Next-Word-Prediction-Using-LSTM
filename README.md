# Next Word Prediction Using LSTM

## 1. Project Overview

This project focuses on developing a Deep Learning model for **Next Word Prediction** using Long Short-Term Memory (LSTM), a type of Recurrent Neural Network (RNN).

The model learns sequential patterns and contextual relationships between words from a text-based FAQ dataset related to the Data Science Mentorship Program (DSMP 2023). Based on the given input sentence, the trained model predicts the most probable next word.

## 2. Problem Statement

Predicting the next word in a sentence is an important task in Natural Language Processing (NLP). Understanding the relationship between previous words and predicting the most appropriate upcoming word is challenging for traditional approaches.

The objective of this project is to build an LSTM-based Deep Learning model that learns word sequences from textual data and predicts the next word based on the given input context.

## 3. Objectives

- Understand sequential text data.
- Perform text preprocessing and tokenization.
- Convert words into numerical sequences.
- Generate N-gram input sequences.
- Apply padding to maintain uniform sequence lengths.
- Build and train an LSTM-based neural network.
- Predict the next word from a given input sentence.

## 4. Technologies Used

- **Programming Language:** Python
- **Libraries:** NumPy, Pandas
- **Deep Learning Framework:** TensorFlow and Keras
- **Techniques:** NLP, Tokenization, N-gram Generation, Sequence Padding
- **Model:** Long Short-Term Memory (LSTM)

## 5. Dataset Description

The project uses a text-based FAQ dataset related to the Data Science Mentorship Program (DSMP 2023).

The dataset contains information about:
- Program details
- Course fees and duration
- Syllabus and learning modules
- Class schedules
- Payment and registration
- Certificates and placement assistance

## 6. Project Workflow

1. Import required libraries.
2. Load and explore the text dataset.
3. Perform text tokenization.
4. Convert words into numerical sequences.
5. Generate N-gram sequences.
6. Apply sequence padding.
7. Prepare input features and target variables.
8. Build the LSTM model.
9. Compile and train the model.
10. Predict the next word from input text.

## 7. Model Architecture

The LSTM model consists of the following layers:

- **Embedding Layer:** Converts numerical word indices into dense vector representations.
- **LSTM Layer:** Learns sequential relationships and contextual patterns in text.
- **Dense Layer:** Generates prediction scores for possible next words.
- **Softmax Activation:** Converts output scores into probability distributions.

### Model Configuration

- Embedding Dimension: 64
- LSTM Units: 150
- Activation Function: Tanh
- Output Activation: Softmax
- Optimizer: Adam
- Loss Function: Categorical Cross-Entropy
- Training Epochs: 40
- Batch Size: 32

## 8. Prediction

The model accepts an input sentence, converts it into numerical tokens, applies padding, and generates predictions.

The word with the highest predicted probability is selected as the next word.

Example input sentences used in the notebook:

- "What is the fee"
- "What is the fee syllabus"

## 9. Applications

- Predictive text systems
- Smart typing suggestions
- Text autocomplete
- Chatbots
- Natural Language Processing applications
- Language modeling

## 10. Conclusion

This project demonstrates the application of LSTM networks in Natural Language Processing for next-word prediction. Through tokenization, sequence generation, padding, and model training, the model learns patterns from textual data and predicts the most probable next word based on the provided context.

## 11. Future Enhancements

- Train the model using a larger text dataset.
- Improve prediction accuracy through hyperparameter tuning.
- Experiment with Bidirectional LSTM and GRU architectures.
- Develop an interactive web application using Streamlit.
- Extend the model to predict multiple consecutive words.

## 12. Author

**Sruthi Aluvala**

Aspiring Data Analyst | Data Science & Deep Learning Enthusiast
