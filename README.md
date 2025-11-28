# Backward Pass, Gradient Flow & Autograd — Neural Network Demonstration

This project demonstrates how PyTorch performs:
- Forward passes  
- Backpropagation  
- Gradient computation  
- Parameter updates using an optimizer  
- Visualization of predictions before and after training  

The notebook walks through each step clearly, making it ideal for learning how neural networks learn internally.

---

## 📌 Features

- Build a simple neural network using `nn.Module`
- Compute predictions and loss
- Perform automatic differentiation with `autograd`
- Update model parameters with SGD
- Compare predictions before and after one optimization step
- Plot results using Matplotlib

---

## 📂 Project Structure

.
├── backwardpass-gradient-autograd.ipynb
├── requirements.txt
├── README.md
└── .gitignore

yaml
Copy code

---

## 🚀 Setup & Installation

Create a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate   # macOS/Linux
.venv\Scripts\activate      # Windows
Install dependencies:

bash
Copy code
pip install -r requirements.txt
▶️ Run the Notebook
bash
Copy code
jupyter notebook
Open:

Copy code
backwardpass-gradient-autograd.ipynb
📘 License
MIT License — feel free to use and modify for learning or projects.