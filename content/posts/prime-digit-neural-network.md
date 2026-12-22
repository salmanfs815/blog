---
title: "A Neural Network from Scratch That Spots Prime Digits"
date: 2019-12-02
description: "Forward passes, backpropagation and gradient descent written by hand in NumPy, then used to tell handwritten prime digits from composites with 97% accuracy."
tags:
  - projects
  - python
  - machine-learning
  - ai
  - sfu
---

Most people meet neural networks through a library: you stack a few layers, call `fit`, and watch the loss go down. In my artificial intelligence course at SFU (CMPT 310, Fall 2019), the fourth assignment took that library away. We got the skeleton of a multilayer perceptron in Python and NumPy, and had to write the parts that actually make it learn.

The end goal was a fun one: look at a handwritten digit and decide whether it's prime (2, 3, 5 or 7) or not (1, 4, 6, 8 or 9).

## What I built

A neural network learns by repeating two steps. It makes a guess, then works out how wrong the guess was and nudges every weight in the direction that would have made it less wrong. I wrote both halves.

**The layers.** For each fully connected layer I implemented:

- **The forward pass:** multiply the inputs by the layer's weights and add its biases, as one matrix operation for a whole batch of examples at once.
- **The backward pass:** given how the loss changes with the layer's outputs, compute how it changes with the weights, the biases and the layer's inputs. That last gradient is handed back to the layer before it, which is the "back" in backpropagation.
- **The update:** one step of stochastic gradient descent, moving each weight against its gradient by a small learning rate.

**The network.** On top of the layers, I wrote the code that runs a batch forward through every layer to the loss, sends the gradients back through the layers in reverse, and then updates every layer's weights.

Writing it all as NumPy matrix operations, rather than loops over individual neurons, is what made training fast enough to be practical.

## First test: learning a curve

Before trusting the network with images, I checked it on a problem with a known answer. The data came from y = x² plus some random noise, and a small network with one hidden layer of 5 neurons had to learn the curve from the points alone.

![Noisy data points in blue scattered around a parabola, with the network's learned curve in red running through the middle of them.](/images/prime-digit-classifier/regression-fit.png)

The red line is what the network learned. It tracks the parabola closely, with a final validation loss of about 0.012. That was the sign that the forward pass, backpropagation and updates were all correct.

## The real task: prime or not?

The same building blocks then went to work on MNIST, the classic dataset of 28 × 28 pixel handwritten digits:

- **Input:** 784 values, one for each pixel.
- **Hidden layer:** 20 neurons with sigmoid activations.
- **Output:** a single sigmoid neuron, whose value is the network's confidence that the digit is prime.

After 50 epochs of training in mini-batches of 64, the network classified **97.08%** of the validation digits correctly.

## What I took from it

This assignment is where neural networks stopped being magic for me. Once you've derived the gradient of a dense layer yourself, the libraries make a lot more sense. It also taught a habit that applies well beyond machine learning: prove the machinery on a small problem with a known answer before pointing it at the real one.
