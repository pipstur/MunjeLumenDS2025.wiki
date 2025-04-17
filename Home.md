# Roadmap/todo
- [Technical Documentation](https://docs.google.com/document/d/1suN1O_YZEEPqP0qrvLed6Kt5wLBFtF58415pvK0gBVw/edit?usp=sharing)
- [Scientific Project Documentation](https://www.overleaf.com/project/6800e416c970ccfbdb7ef56f)
- [Melanoma Research Notes Google Doc](https://docs.google.com/document/d/1_mQQjcutrXkw18UKucWWEUUEAg2Rw28msqj-p5odbdc/edit?tab=t.68hk453z6a22)
- [Trello Kanban Board](https://trello.com/b/39Ipnzj6/melanoma-lumends2025)

### 1. Competition solution evaluation
#### 1.1. Methodology and appraoch
This category evaluates the quality and reliability of the methodology used in the solution. We will have to write a report in a PDF for this, referencing and justifying relevant parts of our approach.
Key considerations include:
- Alignment with medical practice and prior research. *(Compile in the PDF, where we reference medical papers and such that we researched)*
- Adherence to best practices in data science and statistics to avoid common pitfalls such as overfitting or improper validation. *(DONE, probably)* 
- Robustness of exploratory data analysis (EDA), preprocessing techniques, and feature engineering. *(We could explore the dataset more, in terms of distributions of skin color in the training set, document preprocessing techniques that we're using)*
- Clarity and justification of assumptions, intuition, and methods used to develop the solution. *(This seems to be about explaining why we did all of the things highlighted in this section)*

#### 1.2. Code Quality
This category assesses the quality of the submitted code, emphasizing: 
- Readability and organization. *(Documentation of methods, functions, scripts and so on, in the README and in the python files. We have to tidy up the README, so it reflects relevant things about the current state of the repo)*
- ~Adherence to software engineering best practices, including modularity and maintainability.~ *(DONE)*
- Quality and clarity of documentation, enabling easy understanding of the workflow. *(DONE, but documentation update)*
- Reproducibility of results through the provided scripts and instructions. *(DONE, but documentation update)*
- ~Computational efficiency and resource management.~ *(DONE)*

#### 1.3. Model Performance
This category evaluates the overall performance of the model, focusing on:
- Accuracy, precision, recall, and other relevant metrics on the validation and test datasets. *(The result metrics will be highlighted in a separate PDF, we could even write a paper)*
- ~Stability of results with respect to random seeds and input variations. *(DONE)*~
- Consistency and reliability of predictions across different scenarios. *(DONE? I don't know what different scenarios mean.)*

#### 1.4. Model Fairness
This category assesses the fairness of the model, ensuring equitable performance across different demographic groups. 
Key considerations include:
- Evaluation of specific Al fairness metrics using skin color as a Analysis of result discrepancies with respect to skin color. *(TO DO)*
- The emphasis is on ensuring the model does not exhibit biases and maintains high reliability for all subsets of the population. *(TO DO)*


### 2. Ideas
#### 2.1. Add to preprocessing:
- ~Scaling with padding (bcs scaling can change lesion symmetry)~ (_DONE_)
- ~Lighting normalization (CLAHE, histrogram equalization)~ (_DONE_)
- ~Segmentation of lesion~ (_DONE_)
- Artificial skin tone darkening/color normalization

#### 2.2. Classification and model optimizations
- Model quantization
- Model pruning 
- ~Take best models and make ensembles~ (_DONE_)
- ~Use models with different hyperparameters, different preprocess flags, and different architectures. The more independent they are from each other, the better the ensembles will be~ (_DONE_)
- ~Try different voting schemes~ (_DONE_)
- Try architecture that takes into account bias, namely [LNTL and TABE](https://github.com/pbevan1/Detecting-Melanoma-Fairly)

  
#### 2.2. Towards the end
- ~Build inference script according to competition requirements~ (_DONE_)
- ~Separate requirements.txt for training and inference~ (_DONE_)
- Separate readme for model training and inference, see that documentation is aligned with use case completely
- Make the project into a docker container, so it works on any system the same way
- Make readmes pretty and nice 🌈🌈🌈