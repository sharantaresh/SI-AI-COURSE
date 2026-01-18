# 🎓 Deep Learning & AI Fundamentals - Complete Course

Welcome to the **Deep Learning & AI Fundamentals** course! This comprehensive program takes you from Python basics to deploying production ML systems.

[![Course Website](https://img.shields.io/badge/Website-sharaninitiatives.com-blue)](https://sharaninitiatives.com/courses/deep-learning-ai-fundamentals)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10+-yellow.svg)](https://python.org)

## 📚 Course Overview

**Duration:** 12 weeks  
**Level:** Beginner to Advanced  
**Prerequisites:** Basic programming knowledge  
**Format:** Hands-on Jupyter notebooks + projects

### What You'll Build:
- 🖼️ Image classification system (CNNs)
- 💬 Sentiment analysis chatbot (NLP)
- 🎯 Real-time object detection
- 🤖 Custom neural networks from scratch
- 🚀 Deployed ML APIs

---

## 🗂️ Course Structure

### **Module 1: Python for AI/ML** (Week 1-2)
Master the essential Python libraries for machine learning.

**Notebooks:**
- `01-numpy-basics.ipynb` - NumPy arrays, operations, linear algebra
- `02-pandas-data-manipulation.ipynb` - Data cleaning, exploration, feature engineering
- `03-matplotlib-visualization.ipynb` - Data visualization, ML results plotting

**Assignment:** Customer Churn Prediction - Data Preparation

**Key Skills:** NumPy, Pandas, Matplotlib, Data preprocessing

---

### **Module 2: Machine Learning Foundations** (Week 3-4)
Learn core ML algorithms and concepts.

**Notebooks:**
- `01-linear-regression.ipynb` - Regression from scratch, gradient descent
- `02-logistic-regression.ipynb` - Binary classification, decision boundaries
- `03-model-evaluation.ipynb` - Metrics, cross-validation, hyperparameter tuning

**Assignment:** Customer Segmentation & Prediction System

**Key Skills:** Regression, Classification, Model evaluation, Scikit-learn

---

### **Module 3: Neural Networks from Scratch** (Week 5)
Build deep learning fundamentals from the ground up.

**Notebooks:**
- `01-neural-network-basics.ipynb` - Perceptrons, activation functions
- `02-backpropagation.ipynb` - Training neural networks, gradient descent
- `03-building-mlp.ipynb` - Multi-layer perceptrons, MNIST classification

**Assignment:** Handwritten Digit Recognition (MNIST)

**Key Skills:** Neural networks, Backpropagation, Forward/backward passes

---

### **Module 4: Deep Learning with TensorFlow & PyTorch** (Week 6)
Master industry-standard deep learning frameworks.

**Notebooks:**
- `01-tensorflow-basics.ipynb` - TensorFlow fundamentals, Keras API
- `02-pytorch-basics.ipynb` - PyTorch tensors, autograd, training loops
- `03-framework-comparison.ipynb` - When to use which framework

**Assignment:** Fashion MNIST Classification with Both Frameworks

**Key Skills:** TensorFlow, PyTorch, Model building, Training optimization

---

### **Module 5: Computer Vision** (Week 7-8)
Build image understanding systems.

**Notebooks:**
- `01-cnn-fundamentals.ipynb` - Convolutional layers, pooling, architectures
- `02-transfer-learning.ipynb` - Using pre-trained models (ResNet, VGG)
- `03-object-detection.ipynb` - YOLO, R-CNN, bounding boxes
- `04-image-augmentation.ipynb` - Data augmentation techniques

**Assignment:** Custom Image Classifier for Real-World Dataset

**Key Skills:** CNNs, Transfer learning, Object detection, Image preprocessing

---

### **Module 6: Natural Language Processing** (Week 9)
Process and understand human language.

**Notebooks:**
- `01-text-preprocessing.ipynb` - Tokenization, embeddings, word vectors
- `02-rnns-and-lstm.ipynb` - Sequential models, sentiment analysis
- `03-transformers.ipynb` - Attention mechanism, BERT, GPT concepts
- `04-text-generation.ipynb` - Building text generation models

**Assignment:** Sentiment Analysis & Text Classification System

**Key Skills:** NLP, RNNs, Transformers, Text embeddings

---

### **Module 7: Advanced Topics** (Week 10)
Explore cutting-edge ML techniques.

**Notebooks:**
- `01-gans.ipynb` - Generative Adversarial Networks, image generation
- `02-autoencoders.ipynb` - Dimensionality reduction, anomaly detection
- `03-reinforcement-learning.ipynb` - Q-learning, policy gradients
- `04-model-interpretability.ipynb` - SHAP, LIME, explainable AI

**Assignment:** Build a GAN to Generate Synthetic Images

**Key Skills:** GANs, RL basics, Model interpretability

---

### **Module 8: MLOps & Deployment** (Week 11-12)
Take models from notebook to production.

**Notebooks:**
- `01-model-deployment.ipynb` - Flask/FastAPI, REST APIs
- `02-docker-containers.ipynb` - Containerizing ML applications
- `03-cloud-deployment.ipynb` - AWS/GCP deployment
- `04-model-monitoring.ipynb` - Performance tracking, drift detection

**Final Project:** End-to-End ML System (Data → Model → API → Deployment)

**Key Skills:** APIs, Docker, Cloud deployment, ML monitoring

---

## 🚀 Getting Started

### Prerequisites
- Python 3.10 or higher
- Basic programming knowledge
- 8GB RAM minimum (16GB recommended)
- Internet connection for cloud labs

### Installation

1. **Clone the repository:**
```bash
git clone https://github.com/sharaninitiatives/deep-learning-ai-course.git
cd deep-learning-ai-course
```

2. **Create virtual environment:**
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\\Scripts\\activate
```

3. **Install dependencies:**
```bash
pip install -r requirements.txt
```

4. **Launch Jupyter:**
```bash
jupyter notebook
```

### Using Google Colab (No Installation Required)
Open any notebook directly in Google Colab:
- Click the notebook file
- Click "Open in Colab" button
- Start learning!

---

## 📦 Dependencies

```txt
# Core Libraries
numpy>=1.24.0
pandas>=2.0.0
matplotlib>=3.7.0
seaborn>=0.12.0

# Machine Learning
scikit-learn>=1.3.0
scipy>=1.11.0

# Deep Learning
tensorflow>=2.13.0
torch>=2.0.0
torchvision>=0.15.0

# NLP
transformers>=4.30.0
nltk>=3.8.0
spacy>=3.6.0

# Computer Vision
opencv-python>=4.8.0
pillow>=10.0.0

# Deployment
flask>=2.3.0
fastapi>=0.100.0
docker>=6.1.0

# Utilities
jupyter>=1.0.0
ipywidgets>=8.0.0
tqdm>=4.65.0
```

---

## 📁 Repository Structure

```
deep-learning-ai-course/
│
├── module-01-python-for-ai/
│   ├── notebooks/
│   │   ├── 01-numpy-basics.ipynb
│   │   ├── 02-pandas-data-manipulation.ipynb
│   │   └── 03-matplotlib-visualization.ipynb
│   └── assignments/
│       └── MODULE1_ASSIGNMENT.md
│
├── module-02-ml-foundations/
│   ├── notebooks/
│   └── assignments/
│
├── module-03-neural-networks/
│   ├── notebooks/
│   └── assignments/
│
├── module-04-deep-learning-frameworks/
│   ├── notebooks/
│   └── assignments/
│
├── module-05-computer-vision/
│   ├── notebooks/
│   └── assignments/
│
├── module-06-nlp/
│   ├── notebooks/
│   └── assignments/
│
├── module-07-advanced-topics/
│   ├── notebooks/
│   └── assignments/
│
├── module-08-mlops/
│   ├── notebooks/
│   └── final-project/
│
├── datasets/              # Sample datasets
├── models/                # Pre-trained models
├── utils/                 # Helper functions
├── requirements.txt       # Python dependencies
└── README.md             # This file
```

---

## 🎯 Learning Path

### Recommended Study Schedule

**Weeks 1-2: Python Foundations**
- ✅ Complete Module 1 notebooks
- ✅ Submit Module 1 assignment
- ✅ Practice with real datasets

**Weeks 3-4: Machine Learning Basics**
- ✅ Linear & Logistic Regression
- ✅ Model evaluation techniques
- ✅ Customer segmentation project

**Week 5: Neural Network Theory**
- ✅ Build NN from scratch
- ✅ Understand backpropagation
- ✅ MNIST classification

**Week 6: Deep Learning Frameworks**
- ✅ TensorFlow fundamentals
- ✅ PyTorch basics
- ✅ Framework comparison

**Weeks 7-8: Computer Vision**
- ✅ CNNs and architectures
- ✅ Transfer learning
- ✅ Object detection systems

**Week 9: Natural Language Processing**
- ✅ Text preprocessing
- ✅ RNNs and Transformers
- ✅ Sentiment analysis

**Week 10: Advanced Topics**
- ✅ GANs and Autoencoders
- ✅ Reinforcement learning intro
- ✅ Model interpretability

**Weeks 11-12: MLOps & Deployment**
- ✅ API development
- ✅ Docker containerization
- ✅ Cloud deployment
- ✅ **Final Project**

---

## 💡 Tips for Success

### 1. **Follow the Order**
Modules build on each other. Don't skip ahead!

### 2. **Code Along**
Don't just read - run every code cell and experiment.

### 3. **Complete Assignments**
Assignments solidify your understanding and build your portfolio.

### 4. **Ask Questions**
Use GitHub Issues or course forums when stuck.

### 5. **Build Projects**
Apply concepts to your own datasets and problems.

### 6. **Review Regularly**
Revisit earlier modules as you learn advanced topics.

---

## 🏆 Certification

Upon completing:
- ✅ All 8 modules
- ✅ All assignments (70%+ score)
- ✅ Final project

You'll receive a **Certificate of Completion** from Sharan Initiatives!

---

## 🤝 Contributing

We welcome contributions! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit changes (`git commit -m 'Add new exercise'`)
4. Push to branch (`git push origin feature/improvement`)
5. Open a Pull Request

### Contribution Ideas:
- 🐛 Fix bugs or typos
- 📝 Improve documentation
- 💡 Add new exercises
- 🎨 Enhance visualizations
- 🔧 Optimize code

---

## 📞 Support

- **Website:** [sharaninitiatives.com](https://sharaninitiatives.com)
- **Course Page:** [sharaninitiatives.com/courses/deep-learning-ai-fundamentals](https://sharaninitiatives.com/courses/deep-learning-ai-fundamentals)
- **Issues:** [GitHub Issues](https://github.com/sharaninitiatives/deep-learning-ai-course/issues)
- **Email:** courses@sharaninitiatives.com

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🌟 Acknowledgments

Special thanks to:
- The open-source ML community
- TensorFlow and PyTorch teams
- Scikit-learn contributors
- Course beta testers and students

---

## 📊 Course Statistics

- **Total Notebooks:** 30+
- **Code Examples:** 500+
- **Exercises:** 100+
- **Projects:** 10+
- **Lines of Code:** 10,000+

---

## 🚀 Next Steps

Ready to start? 

1. ⭐ Star this repository
2. 📂 Clone it locally
3. 📓 Open `module-01-python-for-ai/notebooks/01-numpy-basics.ipynb`
4. 🎓 Start learning!

**Good luck on your AI journey! 🤖✨**

---

**Course:** Deep Learning & AI Fundamentals  
**Organization:** Sharan Initiatives  
**Website:** [sharaninitiatives.com](https://sharaninitiatives.com)  
**Last Updated:** January 2026
