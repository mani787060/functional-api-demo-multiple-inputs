# 🧠 Functional API Demo — Multiple Inputs

## 📌 Overview

**Functional API Demo — Multiple Inputs** is a deep learning experiment that demonstrates how to build a neural network with **multiple input sources using the Keras Functional API**.

Unlike the Sequential API, the Keras Functional API allows us to create more flexible architectures where different inputs can pass through different processing layers before being combined.

This project focuses on understanding the basic architecture and workflow of a **multi-input neural network**.

---

## 🎯 Objective

The main objectives of this project are:

* Understand the Keras Functional API.
* Learn how to create multiple input layers.
* Process different inputs independently.
* Combine multiple input branches into a single network.
* Understand how multi-input models work.
* Learn why the Functional API is useful for complex neural-network architectures.

---

## 🧠 What Is a Multiple-Input Model?

A multiple-input model accepts **more than one input**.

Instead of having a single input flowing through the network, different inputs can be processed separately and later combined.

The basic architecture can be represented as:

```text
                Input 1
                   │
                   ▼
              Processing
                   │
                   │
                   ├──────────┐
                              │
                              ▼
                           Combine
                              │
                              ▼
                         Output Layer
                              │
                              ▼
                           Output
                              ▲
                              │
                Input 2 ──────┘
                   │
                   ▼
              Processing
```

This type of architecture is useful when a prediction depends on different types or groups of information.

---

## 🔀 Why Use Multiple Inputs?

Real-world machine learning problems often contain different types of information.

For example, a model might receive:

* Numerical features.
* Categorical features.
* Image information.
* Text information.
* Metadata.

A Functional API model can process these inputs separately and combine their learned representations before making a final prediction.

---

## ⚙️ Project Workflow

The notebook demonstrates the following general workflow:

1. Import the required TensorFlow/Keras libraries.
2. Define the first input.
3. Define the second input.
4. Create separate processing paths for the inputs.
5. Apply neural-network layers to each input.
6. Combine the processed representations.
7. Pass the combined representation through additional layers.
8. Create the final output layer.
9. Construct the model using the Functional API.
10. Inspect the resulting model architecture.

---

## 🏗️ Model Architecture

The model follows a multi-branch architecture:

```text
Input 1 ──► Hidden Layers ──┐
                            │
                            ├──► Combined Representation
                            │              │
Input 2 ──► Hidden Layers ──┘              ▼
                                      Output Layers
                                           │
                                           ▼
                                        Prediction
```

The important idea is that each input can have its own processing path before the information is merged.

---

## 🆚 Single Input vs Multiple Inputs

| Feature                   | Single-Input Model  | Multiple-Input Model |
| ------------------------- | ------------------- | -------------------- |
| Number of inputs          | One                 | Two or more          |
| Architecture              | Simple              | More flexible        |
| Separate input branches   | ❌                   | ✅                    |
| Combining representations | Usually unnecessary | ✅                    |
| Suitable for complex data | Limited             | ✅                    |
| Functional API support    | ✅                   | ✅                    |

---

## 🛠️ Technologies Used

* **Python**
* **TensorFlow**
* **Keras**
* **NumPy**
* **Jupyter Notebook**

---

## 📂 Project Structure

```text
functional-api-demo-multiple-inputs/
│
├── functional-api-demo-multiple-inputs.ipynb
└── README.md
```

---

## 💡 Key Learning Outcomes

Through this project, I learned:

* How the Keras Functional API handles multiple inputs.
* How to create separate input layers.
* How to build independent processing branches.
* How different branches can be combined.
* How to construct a multi-input Keras model.
* Why the Functional API is more flexible than a simple Sequential architecture.
* How multi-input architectures can be useful for real-world problems.

---

## 🌍 Real-World Applications

Multiple-input neural networks can be useful in applications such as:

* 🏥 Healthcare prediction using different patient data sources.
* 🛒 Recommendation systems combining user and product information.
* 🖼️ Multimodal learning combining images and numerical/text data.
* 💳 Financial prediction using different categories of financial information.
* 📊 Business prediction using multiple feature groups.

---

## 🚀 Possible Future Improvements

This experiment can be extended by:

* Building models with three or more inputs.
* Combining numerical and categorical features.
* Creating image + text multi-input models.
* Experimenting with different layer architectures.
* Comparing multi-input and single-input models.
* Applying the architecture to real-world datasets.
* Exploring multimodal deep learning.

---

## 📌 Project Purpose

This notebook is part of my **Deep Learning learning journey**, focusing on understanding how complex neural-network architectures can be created using the Keras Functional API.

The main goal is to move beyond simple sequential models and understand how multiple independent inputs can be processed and combined within a single neural network.

---

## ⭐ Final Takeaway

The **Keras Functional API** provides the flexibility required to build multi-input neural networks. By processing different inputs through separate branches and combining their representations, we can design models capable of handling more complex real-world problems.

This project provides a foundation for moving toward **multi-input and multimodal deep learning architectures**.
