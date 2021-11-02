Link https://www.kaggle.com/c/cassava-leaf-disease-classification/data
 

Cassava Leaf Disease Classification

Members: Thasina Thabassum, Md Marufi Rahman

Idea description 

We will be Identifying diseased plants from healthy one while using cheaper cameras. We will classify four types of leaf diseases. That disease has a profound detrimental effect on African countries' food supply like in some cases the only solution to curb the spreading of the disease is burning the infected plants.
 

Goals and Objectives: 

Our goal is to classify four diseases 1) Cassava Bacterial Blight (CBB) 2) Cassava Brown Streak Disease (CBSD) 3) Cassava Green Mottle (CGM) 4) Cassava Mosaic Disease (CMD) and the healthy ones. We will be using a dataset from kaggle here is the link (“Cassava Leaf Disease Classification” n.d.). Further goal is to compare different kinds of features to extract and feed that to a model and also apply transfer learning. Lastly, we will try to achieve accuracy as high as possible.

Motivation 

Crop diseases are a major threat to the food cycle and classifying the diseases is a difficult task. Timely and accurate identification of leaf diseases is of great importance for preventing  unnecessary waste of financial and manual laborers. Existing methods of disease detection require farmers to solicit the help of government-funded agricultural experts to visually inspect and diagnose the plants which is an unsustainable, expensive and laborious process. However, with advantage in deep learning models, we can take leverage of it and apply it to classify the disease.

In addition to that, it is more difficult when the quality of the camera is low. Unfortunately most people in the world don't have access to high quality cameras. Therefore it will be highly beneficial to come up with a model that can accurately identify  diseases from the relatively inexpensive camera in the field of agricultural information. 

Significance 

Cassava is a key food security crop grown by smallholder farmers. Around eighty percent of household farms in Sub-Saharan Africa grow this crop. But viral diseases cause major sources of poor yields. We can come up with a solution by artificial intelligence to combat this problem.

Literature Survey 

Deep learning based image classification has been enormously  successful for the last two decades. In classification of medical images  using deep learning methods is common nowadays (Lee and Fujita 2020). Precisely in plant disease identification deep learning models are also being utilized (Saleem, Potgieter, and Mahmood Arif 2019). Sladojevic et al. achieved 96.3 accuracy in classifying 13 different plant diseases using Convolutional Neural Network (CNN) (Sladojevic et al. 2016). Chen et al. performed transfer learning for  maize plant and rice plant disease classification (Chen, Zhang, et al. 2020) and in another study they modified the VGGNet module for the classification (Chen, Chen, et al. 2020). Too et al., compared CNN models VGG16, Inception V4, ResNet50, ResNet101, Resnet152 and DenseNets 121 and showed that the DenseNet architecture used in the study had fewer parameters and the highest test accuracy with 99.75% (Too et al. 2019). There is increasing use of different deep learning architectures on the diagnosis of plant leaf diseases in the literature. 

Objectives 

We will classify each cassava image into four disease categories or a fifth category which will classify as a healthy leaf as mentioned above. Main objective is to see how different type features work well in the downstream analysis as a classification and report a deep learning model.

Features 

A dataset of 21,367 labeled images will be used for this project. Most images are crowdsourced images by farmers and the annotation part was done at the National Crops Resources Research Institute (NaCRRI) in collaboration with the AI lab at Makerere University, Kampala. One sample from the dataset is given below. The details can be found here (Cassava Leaf Disease Classification )

Figure: One training sample from dataset

In terms of features, we might look into color features as affected leaves will have different colors than healthy ones, then if we apply CNN we will need to come with kernels which can detect the leaf edges. Also, we will extract features using VGG16 or AlexNet and see if the classification improves or not.


Expected outcome 

The expected outcome is accuracy to classify the diseases. However, to come with a solution we will learn  how to build a better model for this type of multiclass image classification task. We will also learn to explore different dimensions of feature engineering and deep learning approaches to solve the problem.


References
1. “Cassava Leaf Disease Classification.” n.d. Accessed November 1, 2021. https://kaggle.com/c/cassava-leaf-disease-classification.
2. Chen, Junde, Jinxiu Chen, Defu Zhang, Yuandong Sun, and Y. A. Nanehkaran. 2020. “Using Deep Transfer Learning for Image-Based Plant Disease Identification.” Computers and Electronics in Agriculture. https://doi.org/10.1016/j.compag.2020.105393.
3. Chen, Junde, Defu Zhang, Yaser A. Nanehkaran, and Dele Li. 2020. “Detection of Rice Plant Diseases Based on Deep Transfer Learning.” Journal of the Science of Food and Agriculture 100 (7): 3246–56.
4. Lee, Gobert, and Hiroshi Fujita. 2020. Deep Learning in Medical Image Analysis: Challenges and Applications. Springer Nature.
5. Saleem, Muhammad Hammad, Johan Potgieter, and Khalid Mahmood Arif. 2019. “Plant Disease Detection and Classification by Deep Learning.” Plants 8 (11). https://doi.org/10.3390/plants8110468.
6. Sladojevic, Srdjan, Marko Arsenovic, Andras Anderla, Dubravko Culibrk, and Darko Stefanovic. 2016. “Deep Neural Networks Based Recognition of Plant Diseases by Leaf Image Classification.” Computational Intelligence and Neuroscience 2016 (June): 3289801.
7. Too, Edna Chebet, Li Yujian, Sam Njuki, and Liu Yingchun. 2019. “A Comparative Study of Fine-Tuning Deep Learning Models for Plant Disease Identification.” Computers and Electronics in Agriculture. https://doi.org/10.1016/j.compag.2018.03.032.

