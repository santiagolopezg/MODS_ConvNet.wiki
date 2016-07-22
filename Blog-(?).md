##July 13th, 2016

### Added today:
* Program to build dataset: at the moment, it can create a large dataset of shuffled images, with their corresponding labels (MODS_data.pkl). 
* Trying to get `Dset` to work properly.

### remove various elements from a list 'a', by indexes found in list 'b':  
`>>> w = ['a', 'b', 'c', 'd', 'e']`  
`>>> z = [2, 4]`  
**`>>> current_data = [w[i] for i in z]`**  
`>>> current data`  
`['c', 'e']`  
  
### attempting to install scikit-image, for data augmentation.
Currently working with skimage dev, works in cpu anaconda and spyder app:

`import skimage`  
`from skimage transform as tf`  
`a = scipy.misc.imread('Firefox_wallpaper.png', mode='L')`  
`b = tf.rotate('a', 20.0)`  
`scipy.misc.imshow(b)`  
   

    
### July 15, 2016 - Issues with dataset.data_augment()

So apparently, calling dataset.data_augment() for data augmentation by left-right, top-down and angle rotation causes the RAM saturate. We think that the issue might be that we're using .pkl instead of h5py or other files to save the datasets. At the moment, we've only managed to create datasets with 90 degree rotations of the image, a feat which manages to occupy both 70% of the RAM and around 42 gb of memory. Scaling up the dataset is definitely challenging.
There are a few things that we'll be trying to solve this issue, and free memory:
* use h5py to save data augmented files;
* figure out where we might be saving intermediate lists that occupy space on RAM;
* bypass creating useless lists;

So, I think that for the time being, we'll work with the dataset output from Djoin(). It makes sense, since we'll be working in Keras, which has its own preprocessing and data augmentation tools. We might look into what the issue is with aug() and data_augment() further down the line, but we'll leave it at that for the moment.     

       
