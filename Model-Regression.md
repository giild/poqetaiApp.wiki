# What are model regressions?

At a high level, models prediction performance can degrade during training or after it's deployed. In the case of training, sometimes back-propagation adjusts the weights in a way that negatively impacts accuracy and loss. Sometimes, training is able to recover and continue to improve. Other times, test accuracy and loss degrades to the point where it never recovers. When training doesn't produce good results on the test dataset, the first thing people do is increase the size and variety of the training data.

Performance degradation after it's deployed happens due to changes in the data. When production data no longer matches the distribution of the training data, accuracy and loss degrades and often can not recover. In the situation where live data and training data distribution do not match, a new model is needed. One example of this is autonomous vehicles and perception models. Every FSD system suffers from "out of distribution" errors when it encounters something not in the training data. There are numerous videos on youtube where Tesla FSD thinks an object is one thing and renders it on the screen. People laugh and scratch their head, but it's not a trivial problem.

When a model isn't sufficiently generalized, the chances of regression or poor accuracy increases.

## References

(https://www.nature.com/articles/s41598-022-15245-z)

(https://www.nannyml.com/blog/91-of-ml-perfomance-degrade-in-time)