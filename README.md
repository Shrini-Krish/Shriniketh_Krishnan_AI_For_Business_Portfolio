# Shriniketh_Krishnan_AI_For_Business_Portfolio
Applied AI for Business Learning Portfolio - Hands-on Projects
Applied AI Solutions for Business and Technology<br>
Shriniketh Krishnan<br>
Reflection section<br>
Reflection
Coming into this course, I was already comfortable working with data through SQL, Python, and reporting. What was new for me was deciding whether I could trust a model’s prediction enough to use it in a business process. The end to end machine learning project helped me understand how those decisions start early, from defining what I want to predict to setting aside data so I can test the model on examples it has never seen. As I worked through classification, support vector machines, and decision trees, I started asking different questions about each model. With a decision tree, for example, I could follow the splits and explain how it reached a prediction. That matters in my work because someone on the operations team will eventually ask why a particular record was flagged.

I also got more comfortable preparing data, tuning models, and using visualizations to understand the results. One exercise that stood out to me was using principal component analysis (PCA) to reduce the number of features. I expected fewer features to mean faster training. That was true for the SGD classifier, but the random forest actually took longer to train on the reduced data. That result stuck with me because my first instinct would have been to recommend reducing the features to save time. Now I would test that assumption with the model I plan to use and compare both training time and accuracy. In the Keras project, using TensorBoard helped me see how training and validation loss changed over several epochs. Seeing those curves made it easier to understand when additional training was still helping.

The SMS spam project brought these lessons together for me. I started with actual messages and their labels, prepared the text for classification, and considered what a wrong prediction would mean for the person receiving the message. A legitimate message sent to spam has a different consequence from a spam message reaching someone’s inbox. I see a similar situation in healthcare claims. If I were building a model to flag claims for manual review, I would want to know how many valid claims it sends to an analyst and how many actual exceptions it misses. These projects have prepared me to explain that tradeoff to the people using the model and work with them to decide what level of performance makes sense for their process.

AI Statement<br>
I used generative AI throughout these projects to learn the concepts, understand the code, and debug issues that kept me from moving forward. When I could run a notebook cell but had trouble explaining what it did, I asked AI to walk me through the code step by step. One specific example was the Keras assignment, where I used AI to help me get TensorBoard working and display the training visuals in my notebook. I also used it to understand error messages and identify which part of the code I needed to revisit. Being able to ask follow-up questions about the output helped me connect what I saw in the notebook with the concept I was learning.

Projects completed in this course:<br>
Project 1 Chapter 1: Machine Learning Review<br>
Project 2 Chapter 3: Classification<br>
Project 3 Chapter 5: Support Vector Machines<br>
Project 4 Chapter 6: Decision Trees<br>
Project 5 Chapter 8: Dimensionality Reduction<br>
Project 6 Chapter 10: Artificial Neural Networks<br>
Project 7 Chapter 16: Natural Language Processing<br>
Link to the Project Notebooks:<br> 
Link to Project on Google: (https://drive.google.com/drive/folders/1u8Yx-tcULKznuP8nxQiHfpX4uAqh9e8Y?usp=share_link)
