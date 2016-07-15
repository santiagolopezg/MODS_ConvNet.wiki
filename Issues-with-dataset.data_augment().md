### July 15, 2016

So apparently, calling dataset.data_augment() for data augmentation by left-right, top-down and angle rotation causes the RAM saturate. We think that the issue might be that we're using .pkl instead of h5py or other files to save the datasets. At the moment, we've only managed to create datasets with 90 degree rotations of the image, a feat which manages to occupy both 70% of the RAM and around 42 gb of memory. Scaling up the dataset is definitely challenging.
There are a few things that we'll be trying to solve this issue, and free memory:
* use h5py to save data augmented files;
* figure out where we might be saving intermediate lists that occupy space on RAM;
* bypass creating useless lists;

So, I think that for the time being, we'll work with the dataset output from Djoin(). It makes sense, since we'll be working in Keras, which has its own preprocessing and data augmentation tools. We might look into what the issue is with aug() and data_augment() further down the line, but we'll leave it at that for the moment.