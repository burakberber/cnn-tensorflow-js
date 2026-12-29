# cnn-tensorflow-js

This browser demo trains a convolutional neural network (CNN) to recognize handwritten digits from the MNIST dataset using TensorFlow.js.

## Training

Each input is a 28 × 28 grayscale image. Its one-hot label identifies the correct digit from 0 to 9.

[script.js](./script.js) uses Adam (`tf.train.adam()`) to update the model weights. The loss function, `categoricalCrossentropy`, measures how well the predicted probabilities match the labels.

The demo trains on 5,500 examples and uses 1,000 examples from the test split for validation. Compare the training and validation curves in **Model Training** to see how well the model generalizes.

## Evaluation

After training, open the **Evaluation** tab in tfjs-vis. **Accuracy** shows how often the model recognizes each digit correctly. The **Confusion Matrix** shows which digits it mixes up.

burakberber
