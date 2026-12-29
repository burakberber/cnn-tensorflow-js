# cnn-tensorflow-js

This browser demo trains a convolutional neural network (CNN) to recognize handwritten digits from the MNIST dataset using TensorFlow.js.

## Run locally

From the repository root, start a local server with Python 3:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in a browser with internet access. The page loads TensorFlow.js and tfjs-vis from a CDN, downloads the MNIST data, and starts training automatically.

Use the local URL instead of opening `index.html` directly so the browser can load the JavaScript modules. Press Ctrl+C in the terminal to stop the server.

## Training

Each input is a 28 × 28 grayscale image. Its one-hot label identifies the correct digit from 0 to 9.

[script.js](./script.js) uses Adam (`tf.train.adam()`) to update the model weights. The loss function, `categoricalCrossentropy`, measures how well the predicted probabilities match the labels.

The demo trains on 5,500 examples and uses 1,000 examples from the test split for validation. Compare the training and validation curves in **Model Training** to see how well the model generalizes.

## Evaluation

After training, open the **Evaluation** tab in tfjs-vis. **Accuracy** shows how often the model recognizes each digit correctly. The **Confusion Matrix** shows which digits it mixes up.

burakberber
