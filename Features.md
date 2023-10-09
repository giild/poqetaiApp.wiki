## Project setting

Project setting lets you point to training and test dataset. This makes it easy to scroll through the test results.

![project setting](https://github.com/giild/pocketaiApp/blob/main/screenshot/project_setting.png)

## Training accuracy & loss

You can view the accuracy and loss for the training by selecting HDF5 in the side bar. The loss uses red hue and accuracy uses dashed green lines. In an ideal training session, both training and test loss should be less than 0.05 or 5%. If the loss at the end of training is higher than the first 5 epochs, it indicates the model did not generalize.

![HDF5 model list and chart](https://github.com/giild/pocketaiApp/blob/main/screenshot/hdf5_model_list.png)

## Checkpoint Models

pocketai expects the checkpoint files to have the training and test accuracy loss in the filename. For example: 

weights.19-0.913-0.250-0.770-0.790.h5

weights.[epoch]-[train acc]-[train loss]-[test acc]-[test loss].h5

If you didn't use that naming convention for the checkpoint files, use python to re-run validation and update the filename. We provide an example python script to show how to do run validate and rename the checkpoint file.
[example rename script](https://github.com/giild/pocketai-utilities/wiki/Tensorflow-Examples)

## JSON models

pocketai uses the JSON models. We provide handy utilities to convert Tensorflow/Keras sequential models to JSON format. This makes the model more portable and allows you to read it with the language of your choice. Currently we haven't defined a JSON schema for the JSON format, but it's straight forward. If enough people ask for JSON schema definition, we can add it in future releases.

![List of JSON models](https://github.com/giild/pocketaiApp/blob/main/screenshot/json_model_list.png)

View the layer weights as heatmaps to see relative importance of weights

![Layer weight 1](https://github.com/giild/pocketaiApp/blob/main/screenshot/layer_weights1.png)

![Layer weight 2](https://github.com/giild/pocketaiApp/blob/main/screenshot/layer_weights2.png)

## Checkpoint Diffs

![Model Diff headmap](https://github.com/giild/pocketaiApp/blob/main/screenshot/diff_heatmap.png)

If the model under or overfits, you can compare the epoch weights to visualize the changes. If the training accuracy doesn't get over 50% and loss goes crazy, you can view the changed between any 2 epochs. The heatmap shows how much a weight changed and gives you an indication of which weights caused the regression.

## Errors

Pocketai python scripts can generate reports for the test dataset. Calculate the generalization score for each epoch and get a better idea of how well the model generalized for the test dataset. The python utilities are on github and free for everyone to use. In the future, pocketai will call the python scripts from the UI and make it easier for beginners. 

![List of Test errors and generate reports](https://github.com/giild/pocketaiApp/blob/main/screenshot/error_list.png)

Visualize the errors for each epoch and quickly scroll through the results. Sort or filter the results to get a better understanding of the dataset and what might improve generalization.

![Test errors for Epoch](https://github.com/giild/pocketaiApp/blob/main/screenshot/epoch_test_img_report.png)

Link to tutorial video for errors
 
## Reports

After you use the pocketai python utilities to create error reports, pocketai can create aggregate summaries from the raw reports.

![Training Report](https://github.com/giild/pocketaiApp/blob/main/screenshot/train_session_error_report.png)

Visualize the accuracy of the training session for the test dataset. In an ideal training session, the accuracy across all classes improves and doesn't get worse. If the generalization score for a test image is below 0.5, it indicates the model did not generalize well for that record.

![Generalization Score Report](https://github.com/giild/pocketaiApp/blob/main/screenshot/generalization_distribution.png)

The distribute of generalization score shows you how well a model generalized to the test data. When the model generalizes well for the test data, most of the test data should have scores above 0.80.

## Profiles

Looking at the activations for each layer gives you more details on test failures. If there are epochs that got the prediction correct and wrong for the same image, you can look at the activation heatmap to compare.

![Visualize the activation for each layer output](https://github.com/giild/pocketaiApp/blob/main/screenshot/profile_activation_heatmap.png)

Visualize the difference between two profiles and see which layers are causing errors.

![activation diff 1](https://github.com/giild/pocketaiApp/blob/main/screenshot/profile_diff1.png)

![activation diff 2](https://github.com/giild/pocketaiApp/blob/main/screenshot/profile_diff2.png)

In the future, more reports will be added to make debugging easier.

## CSV log files

![Visualize the activation for each layer output](https://github.com/giild/pocketaiApp/blob/main/screenshot/csv_charts.png)

If you setup the training to save the accuracy and loss to a CSV (comma separated value) file, you can view the results in a line chart. Pocketai expects the first column to be the epoch, followed by the training accuracy, loss, test accuracy, loss. 