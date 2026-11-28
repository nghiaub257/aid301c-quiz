# AID301c — Tổng hợp câu hỏi trắc nghiệm


## Phần 1: AID301c_SU26_RE (thư mục SU26)

### Câu 1

Which tool can help you scale your analysis with such massive data sources ?

- A. Dask
- B. CSV application
- C. Visual Studio Code
- D. Database
- E. Pycharm

**Đáp án đúng: A**

### Câu 2

In the context of machine learning, why is Docker important?

- A. It simplifies data visualization
- B. It provides a standard environment for model deployment
- C. It eliminates the need for coding
- D. It is used for data storage

**Đáp án đúng: B**

### Câu 3

Which of the following is not a valid way to pass parameter to a Spark MLlib model?

- A. Pass a pickle file when the model is declared
- B. Set the named parameters directly when the model is declared
- C. Pass a ParamMap to the .fit() method of the model
- D. Create a ParamMap, update it then pass it to a .fit() method of the model
- E. Pass a ParamMap to the .fit() method of a pipeline

**Đáp án đúng: A**

### Câu 4

If you were to munge the data into a pandas.DataFrame which of the following would describe a reasonable goal for the cleaning process?

- A. customer on the rows and items like total_sales, name, most_bought on the columns
- B. daily revenue on the rows items like customer_name and total on the columns
- C. transactions on the rows and items like customer_name and item_id on the columns
- D. None of the correct answer

**Đáp án đúng: A**

### Câu 5

Which of the following is NOT a component of the confusion matrix?

- A. True Negatives (TN)
- B. False Positives (FP)
- C. True Positives (TP)
- D. Average Score (AS)
- E. False Negatives (FN)

**Đáp án đúng: D**

### Câu 6 (chọn 3 đáp án)

In supervised learning, what is the term for the process of adjusting model parameters based on training data?

- A. Learning
- B. Estimation
- C. Model Fitting
- D. Labeling

**Đáp án đúng: A, B, C**

### Câu 7

What is the primary focus of the F1 Score?

- A. True negatives.
- B. False positives.
- C. True positives and false negatives.
- D. True positives and false positives.

**Đáp án đúng: C**

### Câu 8

What is one way to optimize model training in scikit-learn?

- A. Increase the number of features
- B. Use the njobs argument
- C. Decrease the dataset size
- D. Avoid using any optimization algorithms

**Đáp án đúng: B**

### Câu 9

In the context of topic modeling, what does the bag-of-words representation refer to?

- A. A method of visualizing data in three dimensions.
- B. A technique for organizing documents based on their length.
- C. A way of representing text data by counting the frequency of words.
- D. A model that predicts the next word in a sentence.

**Đáp án đúng: C**

### Câu 10

Which type of service exposes an application to external users?

- A. Cluster IP
- B. Node Port
- C. Load Balancer
- D. Internal Service

**Đáp án đúng: C**

### Câu 11

What is the purpose of kubectl in kubernetes?

- A. Automatic logging of requests and responses
- B. A tool that makes it easy to run a single-node cluster locally
- C. The primary node agent on each node, responsible for the processes running on that machine
- D. The CLI for communicating with the kubernetes cluster

**Đáp án đúng: D**

### Câu 12

Which of the following is a key benefit of using Docker?

- A. It requires more resources than virtual machines
- B. It allows for easier deployment of applications
- C. It is only suitable for small applications
- D. It does not support multiple applications

**Đáp án đúng: B**

### Câu 13

What will the management team want to know after the sales data is released?

- A. The number of products sold
- B. If the teams are well-optimized based on historical sales data
- C. The marketing budget for each team
- D. The demographics of the customers

**Đáp án đúng: B**

### Câu 14

In the OSEMN framework, what does the "S" stand for?

- A. Scrubbing
- B. Sampling
- C. Structuring
- D. Storing

**Đáp án đúng: A**

### Câu 15

Which of the following is a key aspect of applying data transformations?

- A. Data collection
- B. Iteration
- C. Data visualization
- D. Data storage

**Đáp án đúng: B**

### Câu 16

Which of the following is NOT an example of assumption that you work with when making probability statements about a sample of data?

- A. That there is an underlying population that your sample comes from
- B. That the population follows an assumed probability distribution
- C. That the observations in your sample are independent and identically distributed
- D. That random variables represent the possible values that the data can take
- E. That the probability statement applies to one observation at a time in a data set

**Đáp án đúng: E**

### Câu 17

What percentage of a data scientist's time can be spent on data cleaning?

- A. 10%
- B. 30%
- C. 60%
- D. 90%

**Đáp án đúng: C**

### Câu 18

Which tool can be used to verify the robustness of machine learning models?

- A. TensorFlow
- B. Adversarial Robustness Toolbox
- C. Scikit-learn
- D. Keras

**Đáp án đúng: B**

### Câu 19

If you have data with a large number of features and you are sure that it will take some time to train and tune the model, which approach is LEAST likely to result in a speed improvement during grid-searching?

- A. In your pipeline use variance thresholding to limit the number of features
- B. Use the Shuffle and split form of cross-validation
- C. Use a randomized grid search form of cross validation
- D. Randomly subset the data
- E. Use PCA to reduce the dimensionality of the data before training

**Đáp án đúng: B**

### Câu 20

What is the purpose of the classification_report in sklearn?

- A. To visualize data
- B. To summarize model performance
- C. To preprocess data
- D. To train a model

**Đáp án đúng: B**

### Câu 21

Gaussian distribution
The Gaussian or Normal distribution is use heavily throughout statistics and data science. Lets assume scores for this assessment have a mean of 50% and a standard deviation of 20%.
Represent these data with a Normal distribution
What is the probability of observing a score >= 80?
Use 50.0, 20.0, and 80 for your input values

```python
import scipy.stats as stats

def gaussian_distribution(loc_val, scale_val, cdf_val):
    """
    INPUT: loc (mean of the distribution), scale (standard deviation of the distribution), and cdf values
    OUTPUT: determined probability
    """

    //Code here?
    return probability
```

- A. probability = 1 - stats.norm.cdf(cdf_val, loc=loc_val, scale=scale_val)
- B. probability = stats.norm.cdf(cdf_val, loc=loc_val, scale=scale_val)
- C. probability = 1 - stats.cdf(cdf_val, loc=loc_val, scale=scale_val)
- D. probability = 1 - stats.norm(cdf_val, loc=loc_val, scale=scale_val)

**Đáp án đúng: A**

### Câu 22

What does RMSE stand for?

- A. Root Mean Square Error
- B. Relative Mean Squared Error
- C. Random Mean Square Evaluation
- D. Root Mean Squared Evaluation

**Đáp án đúng: A**

### Câu 23

What is the primary purpose of the pyplot module in Matplotlib?

- A. To create complex web applications
- B. To provide a functional interface for simple interactive use
- C. To manage data storage
- D. To perform statistical analysis

**Đáp án đúng: B**

### Câu 24

What type of supervised learning is used when predicting a real-valued outcome?

- A. Classification
- B. Regression
- C. Clustering
- D. Reinforcement Learning

**Đáp án đúng: B**

### Câu 25

What file format does Kubernetes use to define resources for deployment?

- A. JSON
- B. XML
- C. YAML
- D. CSV

**Đáp án đúng: C**

### Câu 26

The .fit_transform method corresponds to which scikit-learn interface(s)?

- A. Transformer, Estimator, Predictor
- B. Transformer, Estimator
- C. Estimator, Predictor
- D. Transformer
- E. Transformer, Predictor

**Đáp án đúng: B**

### Câu 27

Docker images are the basis of containers. It is possible to pull an image from the registry and ask the Docker client to run a container based on that image. Some images are official while many others are user defined.

- A. True
- B. False

**Đáp án đúng: A**

### Câu 28 (chọn 3 đáp án)

Thinking with the lens of the scientific process, what would your next steps be if you wanted to decide where to open the next store for your sled business?

- A. Start pulling sales and other data to create a business viability assessment for Vermont
- B. Gather more data and repeat the snowfall experiment
- C. Gather different data say snowfall by county and repeat the experiment
- D. Start a business viability assessment for all three states

**Đáp án đúng: A, B, C**

### Câu 29

What happens if a pod fails in a Kubernetes deployment?

- A. The deployment is deleted
- B. A new pod is created to replace it
- C. The application stops running
- D. The kubelet is notified

**Đáp án đúng: B**

### Câu 30

A simple CNN that runs on all ten classes and uses all of the data obtains approximately what level of accuracy?

- A. 62-77%
- B. 78-83%
- C. 84-89%
- D. 90-94%
- E. 95-99%

**Đáp án đúng: A**

### Câu 31

Though the emphasis may change, which two elements are both essential and common to all three process models we talked about?

- A. prediction, recommendation
- B. data mining, data cleaning
- C. resolve the business question, feedback loops
- D. testing, model deployment

**Đáp án đúng: C**

### Câu 32

What is the role of Kube DNS in Kubernetes?

- A. To manage the API server
- B. To provide service discovery for pods
- C. To monitor application health
- D. To create YAML manifests

**Đáp án đúng: B**

### Câu 33

Your company is convinced it is time to change the nature of your companies core product and management has come to ask your advise. Which question DOES NOT exemplify scientific thinking in this situation?

- A. Do we have any data like a corpus of customer feedback to support this decision?
- B. Can we run an experiment like A/B testing to see if it helps support this decision?
- C. Which members of leadership support this decision?
- D. Have any other companies been successful making a comparable change?

**Đáp án đúng: C**

### Câu 34

Which of the following is least likely to be a use case for Docker containers?

- A. Microservices: many loosely coupled and independently deployable services
- B. DevOps/Data Engineers use containers as a common platform for many teams
- C. Avoid install overhead with a Spark environment
- D. Hybrid, multi-cloud portability for a machine learning model
- E. Replacement for a standard virtual machine

**Đáp án đúng: E**

### Câu 35

The Watson Visual Recognition service can only be accessed using an API key via Python or curl.

- A. True
- B. False

**Đáp án đúng: B**

### Câu 36

Which of the following are three services provided by IBM Watson OpenScale?

- A. Automatic CSS-HTML Generation, Hyperparameter Tuning, Performance Metrics
- B. Compliance, Cross Regional Availabilty, Automatic Backup
- C. Drift Monitoring, Fairness, Explainability
- D. General Artificial Intelligence, Time Travel, World Domination

**Đáp án đúng: C**

### Câu 37

Which of the following model is not an example of an ensemble approach to learning?

- A. Decision tree
- B. Random forest
- C. Boosting
- D. Model stacking
- E. Gradient boosting

**Đáp án đúng: A**

### Câu 38

Which of the following is NOT true about Python?

- A. Python code can run in IPython and Jupyter notebooks
- B. Python allows for the inclusion of comments and pseudocode to better organize code
- C. Users can save py files with an editor then subsequently execute them from the command line
- D. Base Python automatically parallelizes processing across cores when multiple cores are available
- E. Python allows users to save multiple functions in a .py file then import those functions in a different file

**Đáp án đúng: D**

### Câu 39

What is the community package of the Docker Engine called?

- A. docker-io
- B. docker-ce
- C. docker-compose
- D. docker-toolbox

**Đáp án đúng: B**

### Câu 40

Which of the following is a common challenge when optimizing code for machine learning models?

- A. Lack of available data
- B. Difficulty in improving training time for large models
- C. Inability to use multiple GPUs
- D. Limited programming languages available

**Đáp án đúng: B**

### Câu 41

Which command is used to install the Watson Developer Cloud Python SDK?

- A. pip install ibm-watson
- B. pip install --upgrade ibm-watson
- C. install ibm-watson
- D. upgrade ibm-watson

**Đáp án đúng: B**

### Câu 42

Which type of recommender system is readily available in Spark Machine learning?

- A. Utility-based recommender systems
- B. Collaborative-based recommender systems
- C. Content-based recommender systems
- D. Hybrid recommender systems
- E. Demographics-based recommender systems

**Đáp án đúng: B**

### Câu 43

Which of the following is NOT a feature of Plotly?

- A. Creating interactive plots
- B. Accessing from a Python notebook
- C. Generating static images only
- D. Offering unique chart types like contour plots

**Đáp án đúng: C**

### Câu 44

Which of the following classifiers is inherently designed for multiclass classification?

- A. Linear Regression
- B. Naive Bayes
- C. K-Means Clustering
- D. Decision Trees (in binary mode)

**Đáp án đúng: B**

### Câu 45

Which of the following is NOT a type of interface in scikit-learn?

- A. Transformer interface
- B. Estimator interface
- C. Predictor interface
- D. Classifier interface

**Đáp án đúng: D**

### Câu 46

What is a poisoning attack?

- A. An attack that occurs during model deployment
- B. An attack that injects malicious data into the training set
- C. An attack that modifies the model's architecture
- D. An attack that occurs only at test time

**Đáp án đúng: B**

### Câu 47

AAVAIL Management has described their needs to you in the language of business. How would you describe this project in the language of Data Science?

- A. Recommender system
- B. A/B Testing
- C. Dimensionality Reduction
- D. Regression Analysis
- E. Unsupervised Learning
- F. Classification Analysis

**Đáp án đúng: F**

### Câu 48

There are many ways to carry out statistical inference. Which one method of the following is NOT used to compute estimates in the context of statistical inference.

- A. Null Hypothesis Significance Testing (NHST)
- B. Maximum Likelihood Estimation (MLE)
- C. Markov Chain Monte Carlo (MCMC)
- D. Expectation Maximization (EM)
- E. Simulation via Permutations

**Đáp án đúng: A**

### Câu 49

What is a key advantage of using NoSQL databases?

- A. They impose a strict schema on data
- B. They handle messy data better than relational databases
- C. They are only suitable for small datasets
- D. They require complex SQL queries

**Đáp án đúng: B**

### Câu 50

What is the purpose of logging in model performance monitoring?

- A. To increase the size of the dataset
- B. To track changes and identify performance issues
- C. To improve the user interface
- D. To reduce computational costs

**Đáp án đúng: B**


## Phần 2: AID301c_SU26_FE retake (thư mục SU26_FE_ retake)

### Câu 1

Which of the following best describes multiclass classification?

- A. Each sample can have multiple labels.
- B. Each sample is assigned to only one label.
- C. It is limited to two classes only.
- D. It does not require any evaluation metrics.

**Đáp án đúng: B**

### Câu 2

Which of the following techniques is commonly used to address class imbalance?

- A. Over-sampling
- B. Under-sampling
- C. Both A and B
- D. None of the above

**Đáp án đúng: C**

### Câu 3

Which list contains one or more elements that were presented as non-essential when creating a logging system to monitor the performance of a machine learning model that has been deployed.

- A. request_type, input data
- B. model_version_number, timestamp
- C. predictions/recommendations, timestamp
- D. input_data_summary, runtime

**Đáp án đúng: A**

### Câu 4

During which phase of the design thinking process does AAVAIL move to define challenges?

- A. Empathize
- B. Define
- C. Ideate
- D. Prototype

**Đáp án đúng: B**

### Câu 5

Which of the following was not discussed as a tunable parameter of a neural network?

- A. Hardware availability
- B. Activation functions: sigmoid, tanh, softmax, ReLU, leaky ReLU
- C. Regularization techniques: weight decay, early stopping, dropout
- D. Training method: Loss function, learning rate, batch size, number of epochs
- E. Structure: the number of hidden layers, the number of nodes in each layer

**Đáp án đúng: A**

### Câu 6

Which of the following best describes Continuous Deployment?

- A. Manual deployments of software
- B. Automated deployments of software
- C. Merging changes infrequently
- D. Extensive testing before deployment

**Đáp án đúng: B**

### Câu 7

Why is it important to ensure that minimally required data is available?

- A. To reduce the size of the data set
- B. To monitor model performance and debug issues
- C. To make data collection easier
- D. To avoid using log files

**Đáp án đúng: B**

### Câu 8

Where should you store your API key and sensitive information?

- A. In a publicly accessible file
- B. On a machine you trust in a secure file
- C. In a shared document
- D. In the cloud without encryption

**Đáp án đúng: B**

### Câu 9

When training a custom classifier in Watson Visual Recognition the negative images should be:

- A. As visually similar as possible to the positive images
- B. Background images without the positive images
- C. As random as possible to establish a background
- D. Randomly generated from the positive images
- E. Visually distinct from the positive images

**Đáp án đúng: A**

### Câu 10

You may only pass a pickle file to save your model in the your Watson Machine Learning library.

- A. True
- B. False

**Đáp án đúng: B**

### Câu 11

Which of the following is a method used for topic modeling?

- A. Principal Component Analysis (PCA)
- B. Latent Dirichlet Allocation (LDA)
- C. Support Vector Machines (SVM)
- D. K-Means Clustering

**Đáp án đúng: B**

### Câu 12

What is the purpose of the spark-submit command?

- A. To create a Spark cluster
- B. To submit applications to a Spark cluster
- C. To monitor Spark jobs
- D. To install Spark

**Đáp án đúng: B**

### Câu 13

What is a potential consequence of software changes on model performance?

- A. Improved accuracy
- B. Performance drift
- C. Increased training time
- D. No impact at all

**Đáp án đúng: B**

### Câu 14

What is the primary purpose of Natural Language Processing (NLP)?

- A. To create visual content
- B. To analyze and understand human language
- C. To develop hardware components
- D. To manage databases

**Đáp án đúng: B**

### Câu 15

Which types of programming tasks best describes what you are expected to already have some familiarity with before beginning this course?

- A. dashboarding, high performance computing, and code profiling
- B. numeric computing, data munging, data visualization and data modeling
- C. convex optimization, python programming, statistical programming
- D. continuous integration, linear programming, and data exploration

**Đáp án đúng: B**

### Câu 16

Which of the following is a common task during the "Define" stage?

- A. Data collection
- B. Data cleaning and preliminary exploratory data analysis
- C. Model training
- D. Business opportunity identification

**Đáp án đúng: D**

### Câu 17

Which of the following is NOT a recommended tool for optimizing code?

- A. Cython
- B. mpi4py
- C. TensorBoard
- D. ipyparallel

**Đáp án đúng: C**

### Câu 18

A typical convolutional neural network is constructed using a combination of convolutional, pooling and dense layers.

- A. True
- B. False

**Đáp án đúng: A**

### Câu 19

Which method can be used to compare distributions of data?

- A. Linear regression
- B. Kullback-Leibler divergence
- C. Decision trees
- D. Neural networks

**Đáp án đúng: B**

### Câu 20

In which situation would you most strongly consider MAE over RMSE as a regression metric?

- A. where we would like to interpret the error metric in terms of the original units
- B. like predicting daily temperature where we expect a small range of values
- C. like predicting time to failure for a machine where we expect a long tailed distribution of values
- D. like predicting the category or topic associated with a document
- E. where we would like to interpret the error metric as a squared version of the original units

**Đáp án đúng: C**

### Câu 21

What does the --executor-memory option specify in the spark-submit command?

- A. The amount of memory allocated to the driver
- B. The amount of memory allocated to each executor
- C. The total memory for the Spark application
- D. The memory required for the script

**Đáp án đúng: B**

### Câu 22

Which file format is commonly used for storing structured data in a tabular format?

- A. JSON
- B. XML
- C. CSV
- D. TXT

**Đáp án đúng: C**

### Câu 23

Which of the following is not an example of a variant/application of gradient decent that we have covered?

- A. batch gradient descent
- B. mini-batch gradient descent
- C. regularized gradient decent
- D. stochastic gradient descent
- E. gradient descent applied to regression

**Đáp án đúng: C**

### Câu 24

Which of the following can lead to sampling bias?

- A. Using a larger dataset
- B. Under-representing certain subgroups in the data
- C. Increasing the number of features
- D. Using cross-validation

**Đáp án đúng: B**

### Câu 25

Lets imagine there is a start-up that has a speech-to-text service that incorporates gestures and body language into its output. They offer annotated meeting reports as a product and customers are generally very satisfied, but sales to new customers tend to be very slow to acquire. Which of the following business opportunities should be the highest priority?

- A. Develop and delivery new products to existing customers
- B. Develop new products and target new customers
- C. Use customer segmentation and/or market analysis to help marketing with new customers
- D. Use customer segmentation and/or market analysis to move into a different market

**Đáp án đúng: C**

### Câu 26

Which of the following best describes the quality of data?

- A. It only refers to the data collection methods.
- B. It includes both the observations and the maturity of the data.
- C. It is irrelevant to project success.
- D. It is solely determined by the data storage system.

**Đáp án đúng: B**

### Câu 27 (chọn 3 đáp án)

Which tasks should be included in a data ingestion pipeline? (Choose one or more)

- A. Account for missing data, faulty data, repeated observations and other data integrity issues
- B. Ensure that expected data is returned given a specific set of parameters
- C. Ensure that an expected format is returned
- D. Ensure that models produce expected results

**Đáp án đúng: A, B, C**

### Câu 28

Which of the following is a common use case for NLP in large enterprises?

- A. Managing financial transactions
- B. Processing and analyzing customer feedback
- C. Designing physical products
- D. Conducting scientific experiments

**Đáp án đúng: B**

### Câu 29

If we continue to add GPUs or other computational resources, the time it takes to train a model will always continue to decrease.

- A. True
- B. False

**Đáp án đúng: B**

### Câu 30

What does a Docker container include?

- A. Only the application code
- B. Code, runtime libraries, and a private filesystem
- C. Only the operating system
- D. Only the database

**Đáp án đúng: B**

### Câu 31

Which of the following is NOT normally a part of the EDA process

- A. Visual summaries of the data
- B. Connecting the data to the business opportunity
- C. Communication to stakeholders
- D. Predictive linear or logistic regression

**Đáp án đúng: D**

### Câu 32

Which statement best describes why visualization of topics can have an impact on the business opportunity?

- A. Because sharing with domain experts might enable topic-specific feature engineering
- B. Because visual inspection can help choose the number of topics
- C. Because we are able to see the top words with each topic
- D. Because we are able to see the relative importance of each topic across the corpus
- E. Because domain experts can visually inspect the validity of the topics

**Đáp án đúng: A**

### Câu 33

What is the purpose of Exploratory Data Analysis (EDA)?

- A. To clean the data
- B. To create summaries and visualizations of the data
- C. To build predictive models
- D. To gather raw data

**Đáp án đúng: B**

### Câu 34

Which component is responsible for ensuring that applications are healthy and running in worker nodes?

- A. Kubernetes Master
- B. Kubelet
- C. API Server
- D. Deployment

**Đáp án đúng: B**

### Câu 35

What is emphasized as important when carrying out data visualization in an enterprise context?

- A. Speed of execution
- B. Reproducibility and communication
- C. Complexity of models
- D. Use of advanced algorithms

**Đáp án đúng: B**

### Câu 36

A Spark cluster is generally managed using a Docker container and a YAML file.

- A. True
- B. False

**Đáp án đúng: B**

### Câu 37

What is a common approach used by classifiers that default to a one-vs-all strategy?

- A. A single classifier is trained for all classes.
- B. A different classifier is trained for each label.
- C. All classes are treated as one single class.
- D. It is not applicable to multiclass classification.

**Đáp án đúng: B**

### Câu 38

What is Port Forwarding in Docker?

- A. The process of creating a data file on the local computer that persists after the container is closed
- B. Sending one container to multiple nodes on a multicloud environment
- C. Allowing data to be passed in and out of a docker container and controlling which applications can do this
- D. Building one Docker image using another docker image as a template

**Đáp án đúng: C**

### Câu 39

In a confusion matrix, what does True Positive (TP) represent?

- A. Correctly predicted negative cases
- B. Incorrectly predicted positive cases
- C. Correctly predicted positive cases
- D. Incorrectly predicted negative cases

**Đáp án đúng: C**

### Câu 40

What does a deployment in Kubernetes manage?

- A. The API server
- B. The desired state of applications
- C. The health of worker nodes
- D. The network configuration

**Đáp án đúng: B**

### Câu 41

Which of the following best describes the focus of this course?

- A. Strict adherence to a specific process model
- B. Incorporating best practices into the workflow
- C. Learning only from data science literature
- D. Avoiding any structured approach

**Đáp án đúng: B**

### Câu 42

A data scientist at Company Z sorted the survey responses by whether the respondents used Product 1 or Product 2 and then compiled their ages:

```python
p1_ages = [25., 32., 20., 18., 28., 32., 31., 19., 34., 34., 23., 29., 17.,
           23., 25., 31., 32., 29., 29., 24., 22., 28., 26., 24., 23.]

p2_ages = [20., 25., 27., 19., 22., 26., 24., 27., 24., 20., 25., 28., 18.,
           19., 23., 28., 19., 19., 19., 25., 29., 26., 23., 23., 22.]
```

Of the hypothesis test discussed in these contents what one is the most appropriate for testing the following hypothesis?
There is no age difference, on average, between the users of product 1 and the users of product 2

- A. A 1-sample t-test
- B. A 2-sample t-test assuming equal variance
- C. Z-Test with continuity correction
- D. A 2-sample unequal variances t-test
- E. Binomial Test

**Đáp án đúng: D**

### Câu 43

What is the primary goal of the "Empathize" stage in the data science process?

- A. To gather data
- B. To understand business opportunities
- C. To clean the data
- D. To build a model

**Đáp án đúng: B**

### Câu 44

Which of the following lists contains one or more references to a technology that is not a specific python package used to speed up and improve the performance of python code?

- A. py-cuda, Cython
- B. multiprocessing, mpi4py
- C. subprocessing, symmetric-multiprocessing
- D. threading, ipyparallel

**Đáp án đúng: C**

### Câu 45

Which of the following statements does not describe valid use case for dimensionality reduction?

- A. Principal components analysis to process images used in classification.
- B. Non-negative matrix factorization to resolve topics from a corpus of words.
- C. t-distributed stochastic neighbor embedding to visualize the results of a clustering algorithm.
- D. Using an ANOVA to select a subset of features
- E. Down-sampling of the majority class

**Đáp án đúng: E**

### Câu 46

What is the principal reason to create a virtual environment before creating your model locally?

- A. Because all models should have their own virtual environment
- B. Because it will ensure that the most recent packages are used
- C. Because virtual environments can be containerized easily
- D. Because the Python client for Watson Machine Learning has specific dependencies
- E. Because it ensures that locally created/trained models are compatible with Watson Machine Learning

**Đáp án đúng: E**

### Câu 47

What does ETL stand for in data processing?

- A. Extract, Transform, Load
- B. Evaluate, Test, Load
- C. Extract, Transfer, Load
- D. Evaluate, Transform, Load

**Đáp án đúng: A**

### Câu 48

Which tool is mentioned as an industry standard in the Python ecosystem for data science?

- A. RStudio
- B. Jupyter notebooks
- C. Spyder
- D. Tableau

**Đáp án đúng: B**

### Câu 49

Cross-validation along with train-test splits are critical tools to help ensure our models are well calibrated for unseen data

- A. True
- B. False

**Đáp án đúng: A**

### Câu 50

In the design thinking process, what phase are team members currently working on?

- A. Ideate
- B. Prototype
- C. Empathize
- D. Test

**Đáp án đúng: C**
