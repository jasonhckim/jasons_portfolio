---
title: "Before the products: learning data science from NumPy to neural nets"
description: "Why an e-commerce operator spent 2021–2022 working through the data-science fundamentals — NumPy, pandas, classic ML, and deep learning — one small project at a time."
date: 2022-10-20
---

I run sales and e-commerce operations for a living. But by 2021 it was clear
that the next decade of this job would be about data and AI, and I didn't want
to be the person in the room who could only point at a dashboard. So I went back
to the fundamentals and built things, one small project at a time.

I kept the work in the open on GitHub. Looking back, it reads like a syllabus:

- **The tools first** — [NumPy](https://github.com/jasonhckim/NumPy) and a
  [pandas assignment](https://github.com/jasonhckim/Pandas_Assignment), because
  everything downstream is just arrays and dataframes.
- **Classic ML** — [linear](https://github.com/jasonhckim/Linear_Regression_Project)
  and [logistic regression](https://github.com/jasonhckim/Logistic_Regression_Project),
  [KNN](https://github.com/jasonhckim/KNN_PROJECT), and
  [bagging and boosting](https://github.com/jasonhckim/Bagging_boosting_project) —
  the models that still quietly run most business problems.
- **Unsupervised** — [K-means](https://github.com/jasonhckim/KMeans_Project) and
  [PCA](https://github.com/jasonhckim/PCA_Project), which map cleanly onto
  customer segmentation and feature reduction.
- **Deep learning** — a [CNN](https://github.com/jasonhckim/CNN),
  [NLP projects](https://github.com/jasonhckim/NLP_Projects), and a
  [Keras MNIST](https://github.com/jasonhckim/DNN_Keras_MNIST) deep net, so the
  jump to vision and language models later wouldn't feel like magic.

Alongside the projects I finished Quantum Metric University's coursework in
Data Science, Machine Learning & AI with Python, and Business Analytics for
Leaders — the second one mattered as much as the first, because my job is to
translate models into decisions other people will act on.

None of these notebooks shipped to production. That wasn't the point. The point
was to earn the intuition for when a problem actually needs a model versus a
rule, and to be able to read the code my future systems would depend on. A few
years later that foundation is exactly what lets me build e-commerce automation
instead of just buying it. More on that in later posts.
