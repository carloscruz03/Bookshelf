
![[machine-learning_6.jpg.webp]]

Machine learning is a subfield of artificial intelligence, which is commonly known as the capability of a computer to imitate intelligent human behavior. It refers to create machines that can recognize a visual scene, understand a text written in natural language, or perform an action in the physical world.

>Machine learning is one way to use AI. It was defined in the 1950s by AI pioneer [Arthur Samuel](https://en.wikipedia.org/wiki/Arthur_Samuel) as “the field of study that gives computers the ability to learn without explicitly being programmed.”

>The goal of AI is to create computer models that exhibit “intelligent behaviors” like humans, according to [Boris Katz](https://www.csail.mit.edu/person/boris-katz), a principal research scientist and head of the InfoLab Group at CSAIL.

Machine learning is a branch of artificial intelligence and computer science that consists in the concept and practice of a computer learning to perform operations without the need of being programmed. Along with the usage of mathematical algorithms, machines can find the patterns in the data passed that teach the computer how to do the tasks by it's own instead of relying on programmed pre-defined instructions. 

Writing a program that performs an specific action that takes many time to code and figure a complex code logic is time-consuming. An example of this can be training a computer to recognize pictures of different people. For a human this is easy, but for a computer not so much. You need to program the action of receiving the image, analyze it, find patterns to recognize it like unique elements each has like head proportion or eye color. Machine learning simplifies the process by letting computers learn to program themselves through experience. 

Computers gain these abilities by a process called: **Training**. 

Training, consists of passing raw human-readable data such as simple photos, text, bank transactions, pictures of people or even bakery items, repair records, time series data from sensors, or sales reports. When the computer receives this information, this human-readable data is transformed into structured arrays of numbers: bytes, vectors, and matrices. Sounds are converted into sound waves, speech recordings, and music converted into spectrograms to train speech recognition or sound detection systems.

This happens because computers can't understand information the same way humans do. Computers can only read bytes and binary, so the raw data, human-readable is transformed into a language the computers can understand and read: Binary language, a set of arrays of bytes (0s and 1s) that the computer translates into it's readable language.

In that computer-readable language computers "see" an image by reading a grid of pixels that describe the image. As a computer doesn't listens or sees a video, it reads instead an already converted real-world sound waves and light into a grid of numbers (**digital data**). And with text this is more complex because letters and words don't have an inherent numerical value like pixel brightness does. So for this, we use a process called **Tokenization** and **Embedding**. 

The data is then gathered and prepared to be used as training data, or the information the machine learning model will be trained on. The more data, the better the program.

![[Pasted image 20260917181925.png]]

The prepared data is split into two groups the training set and the test set. The training set makes up a large portion of the data and is used to tune the machine learning models to the highest accuracy.

These trained machines can perform tasks such as reasoning, understanding language, recognizing images, solving problems and making predictions such as Image Recognition, Speech Processing, Language Translation and Recommender Systems. 
#### Companies are already using machine learning in several ways, including:

**Recommendation algorithms.** The recommendation engine behind Netflix and YouTube suggestions, what information appears on your Facebook feed, and product recommendations are fueled by machine learning. The algorithms are trying to learn our preferences to predict what we will want.

**Image analysis and object detection.** Machine learning can analyze images for different information, like learning to identify people and tell them apart though facial recognition algorithms are controversial. 

**Fraud detection**. Machines can analyze patterns, like how someone normally spends or where they normally shop, to identify potentially fraudulent credit card transactions, log-in attempts, or spam emails.

**Automatic helplines or chatbots.** Many companies are deploying online chatbots, in which customers or clients don’t speak to humans, but instead interact with a machine. These algorithms use machine learning and natural language processing, with the bots learning from records of past conversations to come up with appropriate human-like responses.

**Self-driving cars.** Much of the technology behind self-driving cars is based on machine learning, deep learning in particular.

**Medical imaging and diagnostics.** Machine learning programs can be trained to examine medical images or other information and look for certain markers of illness, like a tool that can predict cancer risk based on a mammogram.

The rate of data generation is accelerating, creating more data than ever before, and machine learning helps make it possible to analyze and find value in this vast amount of data. As such, machine learning is opening an entirely new realm of what humans can do with computers and other machines. Machine learning helps businesses with important functions like fraud detection, identifying security threats, personalization and recommendations, automated customer service through chatbots, transcription and translation, data analysis, and more. 

Machine learning is also driving the exciting innovation of tomorrow, such as autonomous vehicles, drones, and airplanes, augmented and virtual reality, and robotics.

Despite its promise, machine learning also brings challenges.

- **Data quality and governance:** Models are only as reliable as the data they learn from. Poor-quality or biased data can lead to inaccurate predictions.
- **Transparency and explainability:** Many ML models—especially deep learning systems—operate as “black boxes,” making it difficult to understand how decisions are made.
- **Ethical use and bias:** Algorithms can unintentionally perpetuate human or societal biases if not carefully managed.
- **Computational requirements:** Training large models requires significant computing power and energy.
- **Integration complexity:** Embedding ML into enterprise systems demands expertise and careful alignment with business processes.