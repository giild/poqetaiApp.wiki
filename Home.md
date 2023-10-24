![pocketai Icon](https://github.com/giild/pocketaiApp/blob/main/images/pocketai_256.png)
![pocketai lite Icon](https://github.com/giild/pocketaiApp/blob/main/images/pocketai-lite_256.png)

Welcome to the pocket ai wiki!

The current plan is to use the wiki as the primary place for product documentation. The wiki should have the most "up-to-date" information on past and current releases of pocketai. If you feel there are topics or features that need more documentation, please create an issue ticket.

Current Release - Beta 0.8 September 2023

* MacOS Ventura 13.5
* Apple Silicon M1 & M2
* Python 3.10
* Tensorflow 2.10
* Tensorflow Dataset 4.8.0
* Tensorflow Metal 0.6.0
* Keras 0.3.5

**Note: Keras is moving to keras_core in the near future. One significant change is keras_core deprecates HDF5 format. The new format has .keras extension. The format is a zip file with 2 metadata files and one h5 file containing the weights. This isn't backward compatible and returns an error if you try to load HDF5 models with keras_core.**

## Welcome Video

## Next Steps

[5 Min Quickstart](https://github.com/giild/ScarabApp/wiki/5-Min-QuickStart)

[10 Min Quickstart](https://github.com/giild/ScarabApp/wiki/Ten-Min-QuickStart)

## Tensorflow Installation

We recommend using Conda and virtual environments. There are example Conda configuration files for MacOS and Windows in the config folder of pocketai-utilties. pocketai is a MacOS app, but we provide Windows configuration for convenience. If you need help installing Tensorflow on Apple Silicon Macbook, follow the youtube video in the link by Jeff Heaton

[pocketai utilities conda config](https://github.com/giild/pocketai-utilities/tree/main/config)

[![Apple Silicon Install](http://img.youtube.com/vi/o4-bI_iZKPA/0.jpg)](https://www.youtube.com/watch?v=o4-bI_iZKPA)

## Model Size Limitation

Models with more than 15 million parameters or have checkpoint files larger than 50 megabytes aren't recommended.

Large model support is coming in a future release. The design of Tensorflow, Keras and pyTorch model API are optimize for training and running models on expensive hardware. We have strategies for working around these design choices. We'll make announcements as the release date gets closer.

## Apple Metal Plugin

If you get a memory error training with Resnet50, DenseNet or MobileNet on MacOS Sonoma, make sure you update XCode. There's changes to Apple Metal API, which requires updating XCode and additional libraries.