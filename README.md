# Spiking Neural Networks: From Neuron Dynamics to Applications

Material for a seminar of nine sessions, given by Erikas Kadiša at the University of Luxembourg. It teaches the
foundations of spiking neural networks and their use in other fields. The material is published as it is written.

[Project page](https://erikonis.github.io/projects/spiking-seminar/)

![Membrane potential of a neuron that rises to a threshold and is reset, and the resulting spikes](images/lif-neuron.png)

*A leaky integrate-and-fire neuron with constant input. When the potential V reaches the threshold θ, the neuron
emits a spike and is reset (slides of lecture 1).*

## Sessions

Each session has an hour of theory, 30 minutes of practice and 30 minutes of discussion.

| | Topic | Material |
|---|---|---|
| 1 | Introduction and prerequisites: overview, mathematics, machine learning | [Slides](lecture%201/L1_Introduction_and_Prerequisites.pdf), [notes](lecture%201/lecture1_notes.pdf), [notebook](lecture%201/L1_from_ODE_to_first_spike.ipynb), [solutions](lecture%201/L1_from_ODE_to_first_spike_solutions.ipynb) |
| 2 | Spike dynamics: LIF and other neuron models | |
| 3 | Synapses, coding and event-based data | |
| 4 | Training I: an SNN is an RNN (surrogate gradients), monitoring | |
| 5 | Training II: conversion, local and online learning | |
| 6 | Architectures: convolutional, recurrent, transformers | |
| 7 | Neuromorphic hardware and energy | |
| 8 | Applications (AIoT, robotics, event vision) and when to use SNNs | |
| 9 | Special topic or capstone project | |

## Lecture 1: from an equation to the first spike

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/erikonis/snn-course/blob/main/lecture%201/L1_from_ODE_to_first_spike.ipynb)

The notebook starts with one differential equation and ends with a neuron that fires. Each exercise consists of one to
three lines to complete, followed by a cell that checks the answer.

1. Euler method on exponential decay, and the step size at which it fails
2. Leaky integrator with input, which suppresses fast changes
3. Threshold and reset: the first spikes, and the firing rate for different inputs
4. The same neuron in PyTorch, as a recurrent loop
5. At home: gradient descent, and a learning rate that is too large

The [solutions](lecture%201/L1_from_ODE_to_first_spike_solutions.ipynb) are stored with their results and plots, so they
can be read without running them.

## Prerequisites

Basic Python. The notes of lecture 1 repeat the mathematics: derivatives, exponentials, simple differential equations.
The notebooks run in Google Colab, for which a free Google account is needed. To run them locally, install the
packages in [`requirements.txt`](requirements.txt). A processor is sufficient.

```bash
pip install -r requirements.txt
jupyter lab
```

## Licence and sources

[MIT](LICENSE). Parts of the first notebook follow Neuromatch Academy (CC BY 4.0, code BSD-3-Clause) and the
tutorials of snnTorch. The notebook names the sections and the changes.
