# Welcome to the Fake Review Detection wiki!
This wiki aims to concisely explain my project on studying Neural Networks and their application done during my tenure as a research intern at the Indira Gandhi Center for Atomic Research, Kalpakkam.

# Motivation
The project aimed at studying Neural Networks, particularly the simple MultiLayer Perceptron and applying my learning to estimating the performance of a HPC computing node based on the hand crafted features. For the dataset, we ran simulations on LINPACK benchmark to gather data and then split it in train and test set. 

# MultiLayer Perceptron

A multilayer perceptron (MLP) is a feedforwardartificial neural networkmodel that maps sets of input
data onto a set of appropriate outputs. An MLP consists of multiple layers of nodes in a directed graph,
with each layer fully connected to the next one. Except for the input nodes, each node is a neuron with a
nonlinear activation function. MLP utilizes a supervised learningtechnique called backpropagation for
training the network. MLP is a modification of the standard linear perceptron and can distinguish data
that are not linearly separable.

We used sigmoid activation function. The neural network here consists of 2 hidden layers of 6 and 5 neurons. The network is fully connected to the layer before it, i.e. no Dropout regularization used.

# Features used

The following 5 features were chosen for estimating the performance of a HPC Cluster. Features used are as follows:

* X86_energy_perf_policy
* MKL_NUM_THREADS
* OMP_NUM_THREADS
* Intel Hyper-Threading
* Intel Turbo Boost