# Assignment 4: Word Embeddings & Sentiment Analysis

## Course Information
- **Course:**  Natural Language Processing (Probabilistic Models)
- **Assignment:** #4 - Word Embeddings
- **Focus:** Continuous Bag of Words (CBOW) Model & Sentiment Analysis

## 📌 Overview
This is the fourth and final programming assignment of Course 2. The main goal was to move beyond simple positive/negative word counting for sentiment analysis and instead learn how to represent words numerically as vectors that capture both **syntactic** (parts of speech) and **semantic** (meaning) structures.

In this assignment, I implemented the **Continuous Bag of Words (CBOW)** model, a classic approach for generating word embeddings from scratch.

## 🎯 What I Learned
- **Training Word Vectors from Scratch:** Built and trained my own word embeddings without using pre-trained models.
- **Creating Batches of Data:** Learned how to efficiently prepare and batch text data for neural network training.
- **Understanding Backpropagation:** Gained hands-on experience with how backpropagation works in the context of word embedding models.
- **Visualizing Word Embeddings:** Plotted and visualized the learned word vectors to see how semantically similar words cluster together.

## ⚙️ Key Skills Practiced
- Continuous Bag of Words (CBOW) implementation
- Numerical representation of text
- Neural network training for NLP
- Data batching techniques
- Word vector visualization

## 🚧 Challenges Faced
1. **Understanding the CBOW Architecture:** Grasping how context words predict a target word required revisiting neural network concepts multiple times.
2. **Backpropagation with Word Vectors:** Implementing backpropagation correctly for embedding layers was tricky, especially ensuring gradient dimensions matched.
3. **Batch Creation for Text Data:** Figuring out how to efficiently create sliding windows of context words and corresponding target words took some trial and error.
4. **Debugging Vector Dimensions:** Keeping track of embedding dimensions, context window sizes, and output layer sizes required careful attention to avoid shape mismatches.

## 📋 Important Submission Notes (AutoGrader)
To avoid `Grader Error: Grader feedback not found` or similar unexpected errors, I made sure NOT to:
- Add any extra `print` statements in the assignment
- Add any extra code cells
- Change any of the function parameters
- Use global variables inside graded exercises (unless specifically instructed)
- Change the assignment code where not required (like creating extra variables)

> 💡 **Tip:** If you run into unexpected grader errors, check the above points first. You can always get a fresh copy of the assignment by following the workspace refresh DeepLearning.AI instructions

## 🛠️ Technologies & Tools
- Python
- NumPy
- Matplotlib (for visualizations)
- Jupyter Notebook / VS Code

## 📈 Results
- Successfully trained word vectors from scratch using the CBOW model.
- Visualized the embeddings and observed meaningful clustering of semantically similar words.
- Built a foundation for understanding word vectors as building blocks for advanced NLP applications.

## 🔗 Related Concepts
- Word2Vec (CBOW & Skip-gram)
- Embedding matrices
- Negative sampling (extension beyond this assignment)
- Sentiment analysis pipelines

## 📚 Acknowledgments
This assignment was completed as part of the NLP specialization |Deeolearning.AI. The CBOW model implementation follows the classic approach introduced by Mikolov et al. (2013).

---
