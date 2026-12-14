# Fashion-MNIST Clothing Classifier

Elizabeth Cordova –Competency 4

A PyTorch prototype that sorts small clothing images into 10 categories. It's a learning prototype, not a finished product.

## Dataset

Xiao, H., Rasul, K., and Vollgraf, R. (2017). Fashion-MNIST: A Novel Image Dataset for Benchmarking Machine Learning Algorithms. arXiv:1708.07747. Distributed under the MIT License.

## How to run it

1. `py -m venv .venv`
2. `.venv\Scripts\python -m pip install -r requirements.txt`
3. Open `CordovaComp4.ipynb`, pick the `.venv` kernel, and click **Run All**.

The images download automatically. I used a fixed seed (42) so results are repeatable.

## What I did

I split the training images into 50,000 for training and 10,000 for validation, built a network with one hidden layer (128 neurons, ReLU), and trained it for 10 epochs. I only used the test set once at the end.

## How it learned

![Training curves](training_curves.png)

Both training and validation loss went down. The model was still learning at epoch 10 and wasn't overfitting.

## Experiment: 128 vs 32 neurons

My prediction: fewer neurons would lower accuracy a little, overfit less, and train faster.

| | 128 neurons | 32 neurons |
|---|---|---|
| Validation accuracy | 88.7% | 87.5% |
| Gap (train - val) | 1.8% | 1.0% |

I was right about accuracy and overfitting, but wrong about speed. Both took the same time. I kept 128 neurons.

## Final test

**88.1% accuracy** on new images. Shirts and coats were the hardest (about 74%). Bags, trousers, and sandals were the easiest (over 96%).

## What I'd test next

- More epochs
- A CNN, which is made for images
- The retailer's real catalog photos

