Training accuracy & loss

![HDF5 model list and chart](https://github.com/giild/ScarabApp/blob/main/screenshot/hdf5_model_list.png)

You can view the accuracy and loss for the training by selecting HDF5 in the side bar. The loss uses red hue and accuracy uses dashed green lines. In an ideal training session, both training and test loss should be less than 0.05 or 5%. If the loss at the end of training is higher than the first 5 epochs, it indicates the model did not generalize.

## Checkpoint Models

Scarab expects the checkpoint files to have the training and test accuracy loss in the filename. For example: 

weights.19-0.913-0.250-0.770-0.790.h5

weights.[epoch]-[train acc]-[train loss]-[test acc]-[test loss].h5

If you didn't use that naming convention for the checkpoint files, use python to re-run validation and update the filename.

## JSON models

Scarab uses the JSON models. We provide handy utilities to convert Tensorflow/Keras sequential models to JSON format. This way, it's portable and can be read by other languages.

## Checkpoint Diffs

## Errors

## Reports

## Profiles