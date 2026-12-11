
# Applied AI Solutions for Business and Technology

**Student Name: Manikumar Jammigumpula**<br>
**University: Southwest Baptist University**<br>
**Course: CIS 5523 - Applied AI Solutions for Business and Technology**<br>
**Academic Portfolio: Machine Learning and Applied Artificial Intelligence**<br>

## Introduction

This repository is a collection of my practical assignments from the Applied AI Solutions for Business and Technology course. It represents my progress in learning how artificial intelligence and machine learning can be used to analyse information, recognise patterns, make predictions, and solve business problems.<br>

The projects cover several stages of machine learning development, starting with basic data analysis and regression and progressing toward classification, neural networks, and natural language processing. Through these assignments, I gained experience working with Python, experimenting with different models, and understanding the reasons behind their performance.<br>

## Reflection

### My Learning Experience

One of the main things I gained from this course was an understanding of how a machine learning project develops from raw data into a working predictive model. Before working through these assignments, I was more focused on understanding individual algorithms. As the course progressed, I realised that the quality of the data, the preparation process, and the way a model is evaluated are also important.<br>

Working with the California housing dataset introduced me to the process of developing a regression model. I explored how data can be transformed into useful features and how different regression algorithms can be compared. This provided a foundation for the remaining assignments and helped me understand the general workflow of a machine learning project.<br>

I also learned that different types of data require different preparation methods. For example, the wine classification project required feature scaling because the measurements had different numerical ranges. In the handwritten digit projects, I worked with numerical representations of images. In the Natural Language Processing project, I had to clean SMS messages and convert words into numerical values before training the model. These experiences helped me understand why preprocessing should be selected based on the characteristics of the dataset.<br>

### Understanding Model Performance

A major change in my understanding of machine learning came from learning how to evaluate models properly. During the Classification project, the DummyClassifier achieved approximately 90.97% accuracy despite being unable to identify the target digit correctly. The SGDClassifier produced better results, but its precision was 83.71% and recall was 65.12%. Looking at these results helped me understand why accuracy should not be the only measurement used when evaluating a classifier.<br>

The Support Vector Machines project also taught me an important lesson about model selection. Initially, the default kernelized SVM performed slightly worse than the linear model. After adjusting the C and gamma hyperparameters, the model achieved approximately 99.26% cross-validation accuracy. It correctly classified 44 out of 45 test samples. I understood from this experiment that choosing a more advanced algorithm does not automatically guarantee better results. The configuration of the model also makes a difference.<br>

Another useful experience was working with Decision Trees. I learned how a tree can become too complicated when it creates many branches to fit the training data. By controlling parameters such as maximum depth and maximum leaf nodes, I explored ways to manage model complexity. Training several smaller trees also introduced me to the idea of combining predictions through majority voting.<br>

### Exploring Advanced Machine Learning Techniques

The later assignments helped me understand some of the more advanced areas of artificial intelligence. In the Dimensionality Reduction project, I worked with handwritten digit images containing 784 features. I explored how t-SNE can represent this information in two dimensions and make similarities between digits easier to observe. Comparing PCA, t-SNE, LLE, MDS, and LDA showed me that each technique has different advantages depending on the purpose of the analysis.<br>

While developing artificial neural networks, I learned how neurons, weights, biases, hidden layers, and activation functions work together. One observation that helped me understand overfitting was that the lowest validation loss occurred at epoch 3, although training continued until epoch 23. The best saved model achieved 97.80% test accuracy. This helped me understand why monitoring validation performance and saving the best model are important parts of neural network development.<br>

The Natural Language Processing assignment introduced me to working with text instead of traditional numerical datasets. I used NLTK for tokenization and CountVectorizer to create a Bag-of-Words representation with a maximum of 5,000 features. I then worked with a neural network containing hidden layers of 64 and 16 neurons to classify SMS messages as ham or spam. This assignment helped me understand how computers can learn useful patterns from written communication.<br>

## Knowledge and Skills Acquired

The assignments provided opportunities to develop skills in several areas of machine learning and artificial intelligence.<br>

### Data Preparation and Analysis

- Preparing raw datasets for machine learning applications.<br>
- Cleaning and transforming numerical and textual information.<br>
- Applying feature scaling and feature engineering techniques.<br>
- Exploring relationships and patterns through data visualization.<br>
- Understanding the importance of training and testing datasets.<br>

### Machine Learning Development

- Implementing regression and classification algorithms.<br>
- Developing linear and nonlinear Support Vector Machine models.<br>
- Understanding Decision Tree structures and decision rules.<br>
- Applying ensemble learning through majority voting.<br>
- Performing dimensionality reduction using PCA and t-SNE.<br>
- Building artificial neural networks with TensorFlow and Keras.<br>
- Developing text classification models using natural language processing.<br>

### Model Evaluation and Improvement

- Comparing regression models using Root Mean Squared Error.<br>
- Interpreting confusion matrices, precision, recall, and F1-scores.<br>
- Understanding ROC curves and AUC scores.<br>
- Selecting model parameters through cross-validation and hyperparameter tuning.<br>
- Recognising overfitting and understanding model generalization.<br>
- Monitoring neural network training using TensorBoard.<br>
- Applying early stopping and model checkpoints.<br>

### Programming and Development Tools

- Python programming.<br>
- NumPy and Pandas for data manipulation.<br>
- Matplotlib for graphical analysis.<br>
- Scikit-learn for machine learning implementation.<br>
- TensorFlow and Keras for neural network development.<br>
- NLTK and CountVectorizer for text preprocessing and representation.<br>
- Google Colab for coding, experimentation, and documentation.<br>

## Connecting Machine Learning with Business Problems

Throughout the course, I tried to understand how the techniques used in the assignments could be applied outside the classroom. I learned that machine learning can help businesses identify useful patterns in their existing information and use those patterns to support future decisions.<br>

For example, Support Vector Machines could help an organization automatically classify documents such as invoices, contracts, and customer requests. The same classification approach could be used in manufacturing to identify defective products based on measurements collected from sensors.<br>

Decision Trees could be useful for logistics companies that want to predict delivery delays. Information such as delivery distance, traffic, weather conditions, and dispatch time could be used to identify deliveries that may not arrive on schedule. The decision rules of the model could also help the company understand the factors contributing to those predictions.<br>

Artificial Neural Networks can support applications such as sales forecasting, fraud detection, product recommendations, and image recognition. Natural Language Processing can be used to organize customer messages, identify unwanted emails, and support automated communication systems.<br>

These examples helped me understand that the purpose of developing a machine learning model is not simply to achieve a high performance score. A useful model should address a specific problem, produce reliable predictions, and provide information that can support meaningful decisions.<br>

## AI Statement

I used Generative AI during this course to support my understanding of machine learning concepts and assist with programming tasks. Gemini in Google Colab was the main AI tool I used across several assignments. In the Classification project, I used AI to generate code for one exercise and understand the differences between accuracy, precision, recall, and F1-score. While working with Support Vector Machines, Gemini helped me generate code, correct errors in the prediction visualization, and understand the purpose of feature scaling. I also used it to develop Decision Tree visualizations and understand how hyperparameters and majority voting influence model performance. During the Dimensionality Reduction assignment, I asked Gemini to explain why the Random Forest and SGD classifiers responded differently after applying PCA. In the Neural Networks project, I used it to understand Keras layers, activation functions, early stopping, and resolve an issue with TensorBoard. For the Natural Language Processing assignment, Gemini helped me investigate a tokenization error and understand text preprocessing functions, numerical representation, and training graphs. I used AI-generated explanations and code suggestions as references while working through the assignments and checked them against the actual notebook outputs. This helped me understand unfamiliar topics and improve my ability to identify programming problems. I also learned that AI-generated information should be examined carefully before it is used in technical work.<br>

## Projects Completed in This Course

### Project 1 Chapter 1: Machine Learning Review

Studied the general machine learning workflow through a California housing price prediction notebook. Explored dataset preparation, regression algorithms, feature transformation, model comparison, cross-validation, and performance optimization.<br>

### Project 2 Chapter 3: Classification

Worked with the MNIST dataset to understand binary classification and handwritten digit recognition. Compared SGDClassifier and DummyClassifier performance and examined classification results using different evaluation metrics. Also explored developing a classifier for the digit 3 and evaluating it through ROC and AUC analysis.<br>

### Project 3 Chapter 5: Support Vector Machines

Applied linear and RBF kernel-based Support Vector Machines to wine classification. Investigated feature scaling, parameter optimization, and prediction visualization. The final tuned classifier correctly identified 44 out of 45 test samples.<br>

### Project 4 Chapter 6: Decision Trees

Worked with the moons dataset to investigate Decision Tree classification. Examined how tree depth, leaf nodes, and sample splitting influence model complexity. Explored ensemble learning by combining predictions from trees trained on smaller subsets of data.<br>

### Project 5 Chapter 8: Dimensionality Reduction

Investigated methods for simplifying and visualizing datasets containing many features. Compared PCA, t-SNE, LLE, MDS, and LDA and examined their effectiveness in representing handwritten digit patterns. Also explored how dimensionality reduction influences classifier performance and training time.<br>

### Project 6 Chapter 10: Artificial Neural Networks

Explored neural network development using TensorFlow and Keras. Studied perceptrons, dense layers, activation functions, learning rates, early stopping, and model checkpoints. Used TensorBoard to examine training and validation performance and identify signs of overfitting.<br>

### Project 7 Chapter 16: Natural Language Processing

Developed a neural network for SMS spam classification. Prepared text using lowercasing, punctuation removal, tokenization, and stopword removal. Converted messages into numerical features using Bag-of-Words and trained a binary classifier to distinguish legitimate messages from spam.<br>

## Link to the Project Notebooks

The supporting project files, Python implementations, visualizations, and Google Colab notebooks are organized in my Google Drive portfolio folder.<br>

[Access My AI for Business Project Portfolio](https://drive.google.com/drive/folders/18-g-5I4l0DaqC0WjKysz42kpjFQKwQdN?usp=sharing)<br>

## Future Learning Goals

Completing this course encouraged me to continue exploring machine learning beyond the techniques covered in these assignments. I would like to gain more experience working with larger datasets, improving predictive models, and developing applications that can be used in practical business environments.<br>

I am also interested in improving my understanding of neural networks and natural language processing because of their applications in automation and intelligent systems. Another area I would like to focus on is understanding how machine learning models can be made more reliable and easier to interpret.<br>

This portfolio serves as a record of the knowledge and practical experience I gained during the course. It provides a foundation for my continued development in artificial intelligence, machine learning, and data-driven business solutions.<br>
