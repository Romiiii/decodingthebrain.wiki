Welcome to the decodingthebrain wiki!

Day 1 (02/02/2021):

Added libraries:
* import scipy.io as sio
* import torch

Each trial is associated with a label, and it is composed of 306 sensors over the span of 375 time units. 

Each subject then has 580 trials and there is a total of 16 subjects for training. 

With this in mind, we conclude that the best model to use is LSTM to have memory of patterns seen before and be able to learn from those (in this case it would be certain sensor behaviors).

We will be using pytorch to implement these. 

One thing to consider -> Export the Lines to an image and then use a convolutional network on that instead. 