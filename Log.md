Welcome to the decodingthebrain wiki!

# Day 1 (02/02/2021):

Added libraries:
* import scipy.io as sio
* import torch

Each trial is associated with a label, and it is composed of 306 sensors over the span of 375 time units. 

Each subject then has 580 trials and there is a total of 16 subjects for training. 

With this in mind, we conclude that the best model to use is LSTM to have memory of patterns seen before and be able to learn from those (in this case it would be certain sensor behaviors).

We will be using pytorch to implement these. 

One thing to consider -> Export the Lines to an image and then use a convolutional network on that instead. 

# Day 2 (08/02/2021):

We used MatPlotLib to visualize the data and concluded there isn't major spikes on the different labels.

We have created a function averageSensorLocal, which takes a single trial data and calculates the average values of 3 consecutive sensors, which are placed in the same region (as specified in the Data description).

We have decided on attempting to use Convolutional Neural Networks as a model, together with LSTMs as discussed previously. 


# Day 3 (15/02/2021):

Started on implementing the Convolutional Network using PyTorch and this reference: https://adventuresinmachinelearning.com/convolutional-neural-networks-tutorial-in-pytorch/

Currently creating our own child class of Dataset using this reference: https://pytorch.org/tutorials/beginner/data_loading_tutorial.html

Ran into issues with installing torchvision, Tiago fixed it by
* Creating a new environment in Anaconda
* Run "conda install pytorch torchvision cudatoolkit=10.2 -c pytorch"
* Install scipy using "conda install scipy"
* Install matplotlib using "conda install matplotlib"
* That should work!

# Day 4 (22/02/2021):

We created the BrainDataset object that stores the data.
We set up an initial convolutional neural network, but the dimensions were way too big so they need to be reduced (in order to not crash any computers).


# Day 5 (11/04/2021):

Since the computer crashed last time we reduced the dimensionality.
We added a function maxPoolSensors that takes the max values over time of sensors.
This seemed to preserve the main peaks of the data and looks promising.

We then tried to run the neural network on a 100 trails, but the dimensionality of the model seems to not match the dimensionality of the data correctly.
Our homework for next time is to both figure out what dimensions should be used in the neural network model and why.
Reading: https://towardsdatascience.com/pytorch-layer-dimensions-what-sizes-should-they-be-and-why-4265a41e01fd

# Day 6 (05/05/2021):

To resolve the issue of dimensional we used print statements in the forward method within the model, this gave us the dimensionality of the data after the convolutional steps.

Following that we ensured that we train our model using all the data available. This was done by simply extending the original array with all the subject files we have. 

We will now run the model overnight and use the Test data to see the accuracy we currently get and will then tune the network base on the results.  
