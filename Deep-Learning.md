# Deep Learning

## 🏛️ Neural Network Fundamentals
A quick-reference guide to the core components of a Neural Network (NN).

### 📥 Input Layer
The **entry point** for your data. It takes raw information—like pixel values of an image or a house's square footage—and passes it into the network without changing it.

### 🕵️ Hidden Layers
The **processing zones** between the input and output. These layers extract features and find hidden patterns in the data. They are called "hidden" because you do not see their intermediate outputs.

### 🎛️ Weights and Biases
The **knobs and levers** that the network tunes during learning. 
* **Weights:** Determine the importance or strength of each incoming connection.
* **Biases:** Shift the entire calculation up or down to help the network fit the data better.

### 🚪 Activation Functions
The **gatekeepers** that decide if a neuron should fire. They add non-linearity to the network, allowing it to learn complex, curving patterns instead of just straight lines.

### 📤 Output Layer
The **final decision maker**. It delivers the final prediction or answer, such as a "yes/no" classification, a specific category name, or a numerical price prediction.


## 🪢 Training a Neural Network
The **learning process** where a network analyzes data, calculates errors, and continuously adjusts its parameters to make accurate predictions.

### 🛠️ Setup and Initialization
The **starting setup** where you define the network's shape and assign random initial values to weights and biases.

### ⏩ Forward Propagation
The **prediction step** where input data travels forward through the network layers to calculate an output.

### 🎯 Measuring Accuracy and Error
The **scoreboard check** that evaluates the model's performance by comparing its predictions against the actual correct answers.

### ⏪ Backpropagation
The **blame assignment** step that works backward through the network to calculate exactly how much each weight contributed to the error.

### 📉 Gradient Descent
The **optimization strategy** that tweaks weights and biases in small steps downward to minimize the overall prediction error.

### ⏱️ Batch and Epochs
The **pacing metrics** where a "batch" is a small chunk of data processed at one time, and an "epoch" is one full pass through the entire dataset.

### 🧪 Validating and Testing
The **final exam** where you grade the trained model on entirely unseen data to ensure it can generalize to the real world.

### 🧠 An Neural Network Model
The **software brain** resulting from training, combining the architecture, weights, and biases into a file ready to make smart predictions.

### ♻️ Reusing Existing Network Architecture
The **blueprint shortcut** of using proven, pre-designed layer structures built by experts instead of inventing a network from scratch.

### 🔓 Using Available Open-Source
The **code acceleration** of leveraging free, public frameworks like PyTorch or Hugging Face to build and deploy systems instantly.

