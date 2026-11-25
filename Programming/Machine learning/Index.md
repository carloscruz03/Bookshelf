1) [[What is Machine learning]]
2) [[Machine learning Model]]
3) [[Machine learning training paradigms]]
4) [[Machine learning algorithms]]
5) [[Training of Machine learning]]
6) [[Tokenization & Embedding]]

Investigate: APR. Technology that tells you how many people are inside your webpage.

Yo quiero explicar
Que es X
Como se compone en el interior
La matematica que se necesita internamente
Los algoritmos que se utilizan y si son los mismo que los tipos
Que son los tipos de machine learning o si son tipos de modelos porque machine learning como tal no tiene tipos porque es el proceso de entrenar a un modelo para que pueda realizar una accion como tal y de ahi es que sale la variedad de los modelos y no de machine learning en si. 
Los paradigmas de entrenamiento y los diferentes algoritmos que utilizan

 #### Tokenization

Tokenization is the process of breaking a sentence into words, each word becomes a "token". The computer breaks the text into smaller pieces called tokens (which can be whole words or pieces of words). 

The tokenization begins when a sentence, for example: `"The cat sits."` is divided by words: `["The", "cat", "sits", "."]`. Each unique word becomes a "token". In the AI's vocabulary, each word or *token* has a specific ID number: `[120, 4322, 1051, 4]`.
#### Embedding

Standard numbers like `4322` don't tell the computer what a "cat" is. To teach the computer to recognize what a "cat" is, the computer converts each ID into a **vector** (a 1D array of numbers) consisting of hundreds of coordinates (e.g., 768 numbers for a standard model). These coordinates represent the _meaning_ of the word based on concepts (e.g., coordinates for "feline", "pet", "animate object"). Words with similar meanings end up with similar numbers.

The sentence becomes a 2D array of dimensions `[Number of Tokens, Embedding Dimensions]`. 

After these processes, computers read the information converted into vectors of data and as mentioned before, computers by the implementation of mathematical algorithms identify patterns to learn how to do actions. 

#### Algorithms

The function of a machine learning system can be **descriptive**, meaning that the system uses the data to explain what happened; **predictive**, meaning the system uses the data to predict what will happen; or **prescriptive**, meaning the system will use the data to make suggestions about what action to take.

## How machine learning learns from data and makes predictions or decisions

### Supervised learning

Uses datasets with labels or structure, where data acts as a teacher and “trains” the machine learning model, increasing its ability to make a prediction or decision. The model learns by comparing its predictions to the actual outcomes and adjusting accordingly, improving accuracy over time.

### Unsupervised learning

Uses datasets without any labels or structure, grouping data into clusters to find patterns and relationships. This technique helps uncover hidden structures in data, making it useful for tasks like customer segmentation and anomaly detection.

### Semi-supervised learning

Combines both labeled and unlabeled data for training. This technique is particularly useful when labeling data is expensive or time-consuming. By using the unlabeled data, the machine learning model improves its learning efficiency and accuracy, making semi-supervised learning a practical technique for many real-world scenarios.

### Reinforcement learning

Involves an agent—a computer program acting on behalf of someone or something—that replaces the human operator. The agent determines outcome based on a feedback loop, learning from feedback signals to improve its performance over time.

### [Deep learning](https://azure.microsoft.com/en-au/resources/cloud-computing-dictionary/what-is-deep-learning)

Uses neural networks with many layers, called deep neural networks, to model complex patterns in data. This subset of machine learning is particularly effective for speech and image recognition, and it excels at handling large amounts of data and solving complex problems in various domains.

### Transfer learning

Is pretrained on one task and then fine-tuned on a related task. This technique is useful when there’s limited data for the new task. By using knowledge from the initial task, transfer learning significantly improves performance and reduces training time for the new task.

### Ensemble learning

Combines multiple models to improve overall performance. By aggregating the predictions of several models, ensemble learning improves accuracy and robustness, outperforming any single model alone.

## Machine learning vs artificial intelligence

Machine learning is part of the [broader field of AI](https://www.sap.com/resources/what-is-artificial-intelligence "broader field of AI"), which refers to the general concept of computers performing tasks that normally require human intelligence. These tasks include reasoning, understanding language, recognizing images, and solving problems.

Machine learning focuses on one critical part of that vision: enabling systems to learn automatically from data.

A simple way to think about it:

- **AI** is the overall discipline of building intelligent systems.
- **Machine learning** is one of the methods that makes AI possible.

AI can include rule-based systems that follow logical patterns designed by humans. Machine learning, by contrast, discovers patterns on its own. Instead of relying on pre-programmed rules, ML algorithms use large amounts of data to detect relationships, make predictions, and adjust their behavior with experience.

In many cases, the boundary between AI and ML can seem fluid. Speech recognition, computer vision, and natural language processing (NLP) all use machine learning as a core technique within broader AI applications. The two fields reinforce each other—AI provides the overarching framework, and ML provides the practical tools for learning from experience.

This distinction matters for organizations adopting AI technologies. When companies integrate AI into business processes, it’s often machine learning that drives the measurable outcomes—whether predicting customer churn, optimizing inventory, or automating quality checks.

## Types of machine learning

Although machine learning takes many forms, most algorithms fall into three main categories: supervised, unsupervised, and reinforcement learning. Each type relies on different kinds of data and achieves different outcomes, but all aim to enable systems to learn from experience and make better decisions over time.

### Supervised learning

In supervised learning, the algorithm is trained on a labeled dataset—one that includes both the inputs and the correct outputs. The system learns to map inputs to outputs by comparing its predictions to the known answers and adjusting until its accuracy improves.

Supervised learning is the most common form of machine learning in business today. It’s used for tasks where historical data provides clear examples of what’s correct, such as predicting customer churn, detecting fraudulent transactions, or classifying images.

For instance, a financial institution might train a model with thousands of labeled transactions marked as either “fraudulent” or “legitimate.” The algorithm studies the characteristics of each transaction—amount, location, time, device type—and learns to recognize the patterns associated with fraud. Once trained, it can flag suspicious transactions in real time, helping prevent losses and reduce manual review.

Supervised learning methods include linear regression, logistic regression, support vector machines, decision trees, and deep neural networks. Each uses a slightly different mathematical approach, but the principle remains the same: learn from examples to predict future outcomes.

### Unsupervised learning

Unsupervised learning deals with unlabeled data—datasets that do not contain predefined answers. Here, the algorithm must find patterns, groupings, or hidden structures entirely on its own.

This approach is useful when organizations have large amounts of raw data but limited knowledge of its internal relationships. For example, a retailer might use unsupervised learning to segment customers based on purchasing behavior, revealing distinct groups that respond to different promotions or product recommendations.

Common unsupervised learning techniques include clustering and dimensionality reduction.

In clustering, algorithms such as K-means and hierarchical clustering automatically group data points that share similar characteristics—helping reveal natural segments, such as groups of customers with comparable behaviors.

Dimensionality reduction methods, such as principal component analysis (PCA), simplify complex datasets by reducing the number of variables while preserving the most important information. This makes it easier to visualize large, high-dimensional data and speeds up model training without significant loss of accuracy.

### Reinforcement learning

Reinforcement learning (RL) is inspired by behavioral psychology. Instead of learning from labeled examples, a reinforcement learning agent learns by interacting with its environment and receiving feedback in the form of rewards or penalties. The goal is to discover which actions lead to the greatest cumulative reward over time.

This approach is used when the best decision depends on a sequence of actions rather than a single prediction. It has enabled breakthroughs in robotics, gaming, and autonomous systems—domains where decisions must adapt dynamically to new information.

For example, in a logistics setting, a reinforcement learning model might learn how to optimize delivery routes. Each decision—such as choosing one road over another—earns feedback based on delivery time and fuel efficiency. Over many iterations, the model learns which strategies produce the best overall outcome.

Reinforcement learning combines exploration (trying new actions) with exploitation (using what it has already learned). This balance allows the system to continuously improve through experience, adjusting its strategy based on outcomes rather than explicit instruction.

Together, these three categories—supervised, unsupervised, and reinforcement learning—form the foundation of machine learning practice.

- **Features and Labels:** **Features** are the inputs or clues you give the machine (e.g., size, location, and age of a house). The **Label** is the final answer or target you want it to predict (e.g., the price of the house). [[1](https://www.sap.com/resources/what-is-machine-learning), [2](https://medium.com/@bskky001/machine-learning-concepts-explained-2-the-four-types-of-machine-learning-4a1deede6744)]
- **Algorithm vs. Model:** An **Algorithm** is the blank blueprint or set of mathematical rules. A **Model** is what you get _after_ you train that algorithm on real data—it is the finalized "brain". [[1](https://www.oracle.com/in/artificial-intelligence/machine-learning/what-is-machine-learning/)]
- **Training vs. Testing Data:** You never test a student using the exact same questions they practiced on. In ML, you split your data: the **Training Set** teaches the model, and the **Testing Set** evaluates how well it actually learned. [[1](https://medium.com/@bskky001/machine-learning-concepts-explained-2-the-four-types-of-machine-learning-4a1deede6744), [2](https://www.geeksforgeeks.org/machine-learning/machine-learning/)]