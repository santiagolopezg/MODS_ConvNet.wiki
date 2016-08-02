##12.07.2016

### Global project objectives:
* Automatize digitalization of MODS for diagnostics
* Develop an algorithm to recognise early growth patterns

### remove various elements from a list 'a', if present in list 'b':  
`>>> a = [1, 2, 3, 4, 5, 6, 7, 8]`  
`>>> b = [2, 4, 6, 7]`  
**`>>> a = [i for i in a if i not in b]`**  
`>>> a`  
`[1, 3, 5, 8]`  
This works to remove various elements that are common to two lists. Removing various elements by index is done differently.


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
   

    
## July 15, 2016 - Issues with dataset.data_augment()

So apparently, calling dataset.data_augment() for data augmentation by left-right, top-down and angle rotation causes the RAM saturate. We think that the issue might be that we're using .pkl instead of h5py or other files to save the datasets. At the moment, we've only managed to create datasets with 90 degree rotations of the image, a feat which manages to occupy both 70% of the RAM and around 42 gb of memory. Scaling up the dataset is definitely challenging.
There are a few things that we'll be trying to solve this issue, and free memory:
* use h5py to save data augmented files;
* figure out where we might be saving intermediate lists that occupy space on RAM;
* bypass creating useless lists;

So, I think that for the time being, we'll work with the dataset output from Djoin(). It makes sense, since we'll be working in Keras, which has its own preprocessing and data augmentation tools. We might look into what the issue is with aug() and data_augment() further down the line, but we'll leave it at that for the moment.     

       
     
## July 21st, 2016 - Corrected a few issues with code to create dataset

So, there were a few things wrong in our first implementation of the code to create cross-validation datasets. I figured out how to correct them, and hopefully that's all that is needed on that side of things.
I'm currently debugging the ConvNet implementation. I hope to get it done soon, so we can get the hyper parameter search under way.     
    
A few things for Mac users:     
* If you're trying to use the `scipy.misc.imshow()` feature, to visualise a temp file generated from an array, you're probably going to end up with either `RuntimeError: "Error saving temporary image data."` or `RuntimeError 'Could not execute image viewer.'` In both of these cases, it seems to happen because the default image viewer is "see", whereas on most Macs, it's Preview. Therefore, you might want to try this:    
`export SCIPY_PIL_IMAGE_VIEWER=/Applications/Preview.app/Contents/MacOS/Preview`    
This changes your default image viewers to Preview. Then, you can try the following changes to pilutil.py - this will be under the `imshow(arr)` function, at around line 430 in my Spyder IDE.     
`import os`    
`import time ## I added this`    
`os.close(fnum)`     
`cmd = os.environ.get('SCIPY_PIL_IMAGE_VIEWER', 'see')`      
`cmd = 'open'  ##I also added this: call for Preview.app`     
`print (fname)`      
`status = os.system("%s %s" % (cmd, fname))`          
`time.sleep(0.9) ##Also added this: change this if I see that the images aren't being produced.`     
`os.unlink(fname)`     
`if status != 0:`     
`raise RuntimeError('Could not execute image viewer.')`     
That should probably fix it. Credit for the above is due to [Darren at stackoverflow](http://stackoverflow.com/questions/34645512/scipy-imshow-conflict-with-el-capitan-sip-and-var-folders/34646093#34646093).            
    
At the moment, I'm also trying to figure out how to connect via SSH to my computer at the lab, but I can't seem to get through, probably due to the proxy set up back there. I will look into this as well.   
   
So yeah, that's about it, for now!      
       
      
## July 22nd, 2016 - Debugged code for dataset, added comments; now debugging code for ConvNet

So, there were a few pretty dumb mistakes with the dataset code. I hadn't realised earlier, and thankfully we caught them on time.       
I am currently debugging the code for the ConvNet. We've basically decided to have Keras perform data augmentation at the moment that it selects a mini-batch. To achieve this, we're using the `ImageDataGenerator()` class, which "[generates mini batches with real-time data augmentation](https://github.com/fchollet/keras/blob/master/keras/preprocessing/image.py)".     

## July 22nd, 2016 - Trying to figure out what the error is      
      
So, now I am sure that the `ImageDataGenerator.flow()` method works, because I've managed to generate and save images generated by it. So, the issue has to be in the `fit_generator()` method.       
For the record, the recurrent error I get is actually twofold:    
     
**1st issue:    **
`Exception in thread Thread-10:`     
`Traceback (most recent call last):`     
  `File "/home/musk/anaconda2/lib/python2.7/threading.py", line 801, in __bootstrap_inner`     
    `self.run()`     
  `File "/home/musk/anaconda2/lib/python2.7/threading.py", line 754, in run`     
    `self.__target(*self.__args, **self.__kwargs)`     
  `File "/home/musk/anaconda2/lib/python2.7/site-packages/keras/engine/training.py", line 404, in data_generator_task`
    `generator_output = next(generator)`     
  `File "/home/musk/anaconda2/lib/python2.7/site-packages/keras/preprocessing/image.py", line 488, in next`     
    `batch_y = self.y[index_array]`     
`TypeError: only integer arrays with one element can be converted to an index`     
     
**2nd issue:     **
`  File "<ipython-input-8-eb28f5535535>", line 1, in <module>`     
    `runfile('/home/musk/MODS_ConvNet/convnet_keras_1.py', wdir='/home/musk/MODS_ConvNet')`     
     
  `File "/home/musk/anaconda2/lib/python2.7/site-packages/spyderlib/widgets/externalshell/sitecustomize.py", line 699, in runfile`     
    `execfile(filename, namespace)`     
     
  `File "/home/musk/anaconda2/lib/python2.7/site-packages/spyderlib/widgets/externalshell/sitecustomize.py", line 81, in execfile`     
    `builtins.execfile(filename, *where)`     
     
  `File "/home/musk/MODS_ConvNet/convnet_keras_1.py", line 242, in <module>`     
    `stat, model = cv_calc(n_dataset, regl1 = j, regl2 = k , weight_init = i, dropout = l, optimize = 'adadelta', bsize = m)`     
     
  `File "/home/musk/MODS_ConvNet/convnet_keras_1.py", line 143, in cv_calc`     
    `model.fit_generator(train_generator, samples_per_epoch=len(X_train), nb_epoch=3, callbacks = [early_stopping, history])`     
     
  `File "/home/musk/anaconda2/lib/python2.7/site-packages/keras/models.py", line 656, in fit_generator`     
    `max_q_size=max_q_size)`     
     
  `File "/home/musk/anaconda2/lib/python2.7/site-packages/keras/engine/training.py", line 1358, in fit_generator`     
    `'or (x, y). Found: ' + str(generator_output))`     
     
`Exception: output of generator should be a tuple (x, y, sample_weight) or (x, y). Found: None`     



