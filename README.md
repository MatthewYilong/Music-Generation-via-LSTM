# Music-Generation-Using-LSTMs

# Music Generation with LSTM

## Overview

This is the final project for CSCI 381 Deep Learning, Spring 2024. The project provides a brief introduction to the LSTM model, its properties, and architecture. It then demonstrates the application of the LSTM model in character-level music generation.

## Dependencies

### Basic

- [Numpy](https://numpy.org/)
- [json](https://docs.python.org/3/library/json.html)
- [os](https://docs.python.org/3/library/os.html)

### Deep Learning

- [PyTorch](https://pytorch.org/)

### Music Processing

- [music21](http://web.mit.edu/music21/)

## Instructions

- **`lstm-intro.ipynb`**: This Jupyter notebook provides a brief introduction to LSTM and a high-level overview of the project for music generation.
- **`music_preprocessing.py`**: This Python file is designed for converting `.mid` and `.krn` files into data trainable for LSTM.
- **`get_data.py`**: This Python file is designed for transforming the training data into `torch.tensors`.
- **`buildLSTM.py`**: This is where the neural network is defined and trained.
- **`generate_music.py`**: This script generates music using the trained model.

### Usage

1. Run `buildLSTM.py` to train the neural network.
2. After training, execute `generate_music.py` to generate new music using a seed of your choice.

## Author

Matthew Wu, Nathaniel Tunggal 

## Reference

This project is inspired by various existing implementations and research on music generation. Most notably, the preprocessing component of this project is inspired by: [Bob Sturm](https://highnoongmt.wordpress.com/2015/05/22/lisls-stis-recurrent-neural-networks-for-folk-music-generation/) and [Valerio Velardo](https://www.youtube.com/watch?v=FLr0r-QhqH0). 
