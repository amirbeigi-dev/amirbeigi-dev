# Amirhossein Beigi

I'm a final-year Artificial Intelligence Engineering student at Bahçeşehir University in Istanbul, graduating in June 2027. I work on models that read and understand language: spoken commands, handwriting, and the documents behind an answer.

**[Portfolio](https://amirbeigi-dev.github.io)** · [LinkedIn](https://www.linkedin.com/in/amirhossein-beigi-2a09a12a3) · [Credly](https://www.credly.com/users/amirhossein-beigi.74456286)

## Main projects

### DeRA-Joint: when should a language model search?

Looking up documents can fix a wrong answer or spoil a right one. My capstone team is building a model that predicts which will happen before any search is made. I lead its mathematical design. This is research in progress, and the model is not trained yet.

### [Voice Action Desktop](https://github.com/Vantage-AILabs/Voice-Action-Desktop): a Windows assistant you can talk to

A team of three built an app that opens programs and organizes files from spoken or typed English. My part was understanding the command: I trained DistilBERT and Qwen3-4B (QLoRA), matched spoken names to real files and apps, and worked on evaluation and integration.

DistilBERT got the intent and every detail right on **81–92%** of commands across four synthetic test sets. It has not been tested on an independent set of real user commands.

[Watch the demo](https://github.com/Vantage-AILabs/Voice-Action-Desktop/blob/main/docs/DEMO.md)

### [NAT-HTR](https://github.com/amirbeigi-dev/NAT-HTR): reading a handwritten line in one pass

TrOCR writes a line one token at a time. I kept its image encoder and replaced the decoder with one that reads the whole line in a single pass. On the IAM test set it gets **6.44%** of characters wrong, against 4.72% for TrOCR. It is about **1.5 times faster** than TrOCR with its decoder cache on, and about 2.9 times faster with the cache off (Tesla T4).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/nat-htr-dark.png">
  <img src="assets/nat-htr-light.png" alt="Character error rate: NAT-HTR 6.44%, TrOCR 4.72%. Time per image on a T4: NAT-HTR 61.0 ms, TrOCR 90.8 ms with its decoder cache on and 175.3 ms with it off.">
</picture>

[How it works](https://github.com/amirbeigi-dev/NAT-HTR#how-it-works) · [Limitations](https://github.com/amirbeigi-dev/NAT-HTR#limitations)

## Course projects

| Project | What I found or built | Work |
| --- | --- | --- |
| [HAR-SVM-PCA](https://github.com/amirbeigi-dev/HAR-SVM-PCA) | Recognises six activities from phone motion data, with 95.1% accuracy on nine new people, from 86% to 100% depending on the person | Solo |
| [Bookstore-API](https://github.com/amirbeigi-dev/Bookstore-API) | A Flask and MongoDB API, packaged with Docker for Kubernetes | Solo |
| [TSP-Metaheuristics](https://github.com/amirbeigi-dev/TSP-Metaheuristics) | Given the same time on 20 maps, simulated annealing beat ant colony and a restarted greedy method | Team of three |
| [Collaborative-Filtering-Recommender](https://github.com/amirbeigi-dev/Collaborative-Filtering-Recommender) | Rating prediction in C++17, a little better than a strong simple baseline on MovieLens. I wrote the core data structures and input handling | Team of four |

## Tools

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat&logo=cplusplus&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)

## Certifications

<a href="https://www.credly.com/badges/b73eb9be-c7bc-4220-bec5-db23b1bee864"><img src="assets/claude-certified-architect-foundations.png" width="120" alt="Claude Certified Architect - Foundations"></a>

**[Claude Certified Architect – Foundations](https://www.credly.com/badges/b73eb9be-c7bc-4220-bec5-db23b1bee864)**, Anthropic, December 2026

| Programme | From | Completed |
| --- | --- | --- |
| [Deep Learning with PyTorch, Keras and Tensorflow](https://www.coursera.org/account/accomplishments/specialization/FU1DG856L3WC) | IBM | May 2026 |
| [Machine Learning](https://www.coursera.org/account/accomplishments/specialization/23EYHJ5EEXMX) | IBM | December 2025 |
| [Explainable AI](https://www.coursera.org/account/accomplishments/specialization/G09FBHU8AE1H) | Duke University | December 2025 |

<details open>
<summary>IBM course badges (12)</summary>

<p>
  <a href="https://www.credly.com/badges/4304fcff-c0c5-4ba3-b425-e017cfa3e35a"><img src="assets/ibm-deep-learning-with-pytorch-keras-and-tensorflow-professi.png" width="100" alt="IBM Deep Learning with PyTorch, Keras and Tensorflow Professional Certificate"></a>
  <a href="https://www.credly.com/badges/743cd5bd-5182-4fec-8dfd-50541001039d"><img src="assets/advanced-deep-learning-specialist.png" width="100" alt="Advanced Deep Learning Specialist"></a>
  <a href="https://www.credly.com/badges/de2aa02f-afa3-4963-8ef5-a4b95e2bdbd6"><img src="assets/ai-capstone-project-with-deep-learning.png" width="100" alt="AI Capstone Project with Deep Learning"></a>
  <a href="https://www.credly.com/badges/4f4a2d44-76e3-487a-8cfd-a52dc26d9f6c"><img src="assets/deep-learning-and-reinforcement-learning.png" width="100" alt="Deep Learning and Reinforcement Learning"></a>
  <a href="https://www.credly.com/badges/a5a3f238-b59e-408c-b3cc-d2019e5a39cc"><img src="assets/deep-learning-essentials-with-keras.png" width="100" alt="Deep Learning Essentials with Keras"></a>
  <a href="https://www.credly.com/badges/f57c1b96-06ca-49ee-9838-f788c0d42eb9"><img src="assets/deep-learning-with-pytorch.png" width="100" alt="Deep Learning with PyTorch"></a>
  <a href="https://www.credly.com/badges/b667b528-78d9-4033-a013-6e1b1f926929"><img src="assets/exploratory-data-analysis-for-machine-learning.png" width="100" alt="Exploratory Data Analysis for Machine Learning"></a>
  <a href="https://www.credly.com/badges/62443672-671f-4783-aca8-b7fce6a1ae96"><img src="assets/introduction-to-neural-networks-with-pytorch.png" width="100" alt="Introduction to Neural Networks with PyTorch"></a>
  <a href="https://www.credly.com/badges/2e833030-c983-4ae1-97aa-cd75050c8f74"><img src="assets/machine-learning-capstone.png" width="100" alt="Machine Learning Capstone"></a>
  <a href="https://www.credly.com/badges/953dd1e8-294b-4b93-bfaa-5a39b32d6a6b"><img src="assets/supervised-machine-learning-classification.png" width="100" alt="Supervised Machine Learning: Classification"></a>
  <a href="https://www.credly.com/badges/33d4da09-cecc-4d52-b9b6-9c7311810fc7"><img src="assets/supervised-machine-learning-regression.png" width="100" alt="Supervised Machine Learning: Regression"></a>
  <a href="https://www.credly.com/badges/c9e14f63-436a-4a6f-9cc7-89b1be371bce"><img src="assets/unsupervised-machine-learning.png" width="100" alt="Unsupervised Machine Learning"></a>
</p>

</details>

Bahçeşehir University Honour Roll in four semesters, including High Honour in Fall 2024.
