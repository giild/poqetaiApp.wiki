This tutorial demonstrates how to create a new project and analyze your model. The requirements for this tutorial:

[Download sample link](https://drive.google.com/file/d/17HmXk1u17q6KKX7QYPdtwZCuSYqpNDLg/view?usp=drive_link)

1. Your own model or use the sample we provide
2. Your own dataset or the tensorflow dataset used by our sample
3. Checkpoint files from a training your model
4. pocketai utilities found at [github repo](https://github.com/giild/pocketai-utilities/)
5. Tensorflow 2.9 or newer
6. Tensorflow Dataset 4.8.0 or newer
7. Python 3.10

## The steps

1. Train your model or download the sample
2. Create a folder for the project
3. Copy the checkpoint files to a sub-folder named hdf5 that you just created
4. Run the model conversion script to create the JSON versions
5. Start pocketai
6. Create the project
7. View the accuracy loss line chart
8. View heatmap of layer weights
9. Create model diff
10. Open CSV log file created by training
