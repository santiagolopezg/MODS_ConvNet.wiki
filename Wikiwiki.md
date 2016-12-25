## December 25th, 2016 - Merry Xmas!          
Implemented my network using the functional API, and am currently training it on the data. Stuff do to next:
- get more data;       
- resize original images to larger dimensions;     
- re-train network with new data and other parameters.     

           

## October 18th, 2016       
Can't figure out what's wrong with either my code or how I'm using it with the current keras / Theano versions. To avoid more trouble, I'll be using the older versions of keras, and Theano 0.8.2, which is working ATM.

## September 12th, 2016 - spreading the good stuff        
I've started running different versions of the code on the other available computers. I've had to install [cuDNN](http://www.pyimagesearch.com/2016/07/04/how-to-install-cuda-toolkit-and-cudnn-for-deep-learning/) (this does help) and [cnmem](https://github.com/NVIDIA/cnmem) (not sure this helps - it also requires installing cmake first).


## September 12th, 2016 - upgraded network up and running        
Am now running `cifar10_foo.py`, the latest version of the code. It's running 67/100 epochs and has 0.9370 accuracy, with current loss = 0.2482. I still have to fine-tune it a bit more, but this is encouraging. The learning rate is 0.003, and I could probably go lower, with even more epochs. I will see how the results turn out, after the 100 epochs. The network is quite a memory hog though, and it takes a really long time to run. I'll try and sort that out too.       
Update: 70 epochs, and 0.9416 accuracy.

## September 6th, 2016 - network up and running
So the latest version of the code is an adaptation of François Chollet's Keras implementation of the CIFAR10 convnet. There are three versions, at the moment (from earliest to latest): `cifar10_clone`, `cifar10_2`, and `cifar10_3`. All run smoothly, but there is still space for improvement. Now we have the code actually working, we can take it from there. For info, cnmem =0.8 and cuDNN 5005 on NVIDIA TITAN X.        


## August 22nd, 2016 - implemented CNMeM and cuDNN        
Set cnmem=.75 in .theanorc, and will see if that helps in any significant way. Also have cuDNN set up.      


## August 17th, 2016 - running out of memory        
      
Have got the code up and running, and after 8 epochs of training (and about 5% of GPU usage), am getting the following error:     
`MemoryError: Error allocating 7216312320 bytes of device memory (out of memory).`     
`Apply node that caused the error: GpuElemwise{sub,no_inplace}(GpuElemwise{Add}[(0, 0)].0, GpuReshape{4}.0)`     
`Toposort index: 112`     
`Inputs types: [CudaNdarrayType(float32, 4D), CudaNdarrayType(float32, (True, True, True, False))]`     
`Inputs shapes: [(2380, 16, 252, 188), (1, 1, 1, 188)]`     
`Inputs strides: [(758016, 47376, 188, 1), (0, 0, 0, 1)]`     
`Inputs values: ['not shown', 'not shown']`     
`Outputs clients: [[GpuElemwise{Composite{(i0 + sqr(i1))},no_inplace}(CudaNdarrayConstant{[[[[  9.99999997e-07]]]]}, GpuElemwise{sub,no_inplace}.0), GpuElemwise{Composite{((i0 * Switch(i1, (i2 / i3), (i4 / i5))) + i6)}}[(0, 2)](GpuReshape{4}.0, GpuFromHost.0, GpuElemwise{sub,no_inplace}.0, GpuElemwise{Composite{(i0 + sqrt(i1))}}[(0, 1)].0, GpuElemwise{Sub}[(0, 0)].0, GpuElemwise{add,no_inplace}.0, GpuReshape{4}.0)]]`     
So it seems that I'm running out of memory. However, this does not seem to be an issue during the first 7 epochs, which is strange, as the program uses consistently the same amount of memory during this time.       
      
More useful stuff:      
- To monitor the GPU usage, I found I could use this terminal prompt:      
`watch -n 1 nvidia-smi`     
This updates the nvidia-smi table of info every second. You can set your own update time, changing '1' by anything else really.     



## August 4nd, 2016 - Code is almost ready for hyperparameter optimisation        
      
It seems as though we've managed to work through most of the bugs in the code. Today, I had a few issues with saving the model, its weights, and the metrics used to evaluate performance. It's been solved, but I'm pretty sure that we'll be facing memory allocation issues.       
I would like to find a way of performing hyperparameter optimisation, using scikit-learn's `GridSearchCV` method, while also using Keras' `ImageDataGenerator.flow()` method to generate more training data. I briefly tried to fool around with it but couldn't get it to work. I'll also look into this later on.       
I also found a cool way of [visualising filters with Keras](https://blog.keras.io/how-convolutional-neural-networks-see-the-world.html). It's also a very interesting read, although I frankly understand very little of it. [This](https://github.com/tdeboissiere/Kaggle/tree/master/StateFarm/DeconvNet) and [this](https://github.com/fchollet/keras/blob/master/examples/conv_filter_visualization.py) are ways of doing it, so I will try and figure out what these feature maps look for in the images fed into the network, and contrast them with the traditional pointers of tuberculosis (according to doctors).      
       
I think what I'll do is actually perform broad hyperparam' search without data augmentation (uniquely using GridSearchCV) to get a sense of which way to look, and then really fine tune the model and the hyperparameters with data augmentation (using Keras' ImageDataGenerator). This, at least until I can figure out how to use them both at the same time.      


## August 3nd, 2016 - Figured out the error!       
         
So apparently, both the data and the labels have to be numpy arrrays... that was pretty dumb. Hint was here:      
           
`batch_y = self.y[index_array]`     
`TypeError: only integer arrays with one element can be converted to an index`      
      
This made apparent that the issue was with the y_train being passed into the generator. Obviously, the latter errors -no generator output (`Exception: output of generator should be a tuple (x, y, sample_weight) or (x, y). Found: None`)- was a cause of the first. Also, reading through [this example](https://github.com/fchollet/keras/blob/master/examples/cifar10_cnn.py) helped a bit, especially this part:     
               
`# convert class vectors to binary class matrices`      
`Y_train = np_utils.to_categorical(y_train, nb_classes)`     
`Y_test = np_utils.to_categorical(y_test, nb_classes)`        
       
So what I was passing as a list had to be a matrix, or I figured, a np.array. This may well have been specified somewhere else, but I had somehow missed it.        
I also found [useful info on data augmentation using ImageDataGenerator.](http://machinelearningmastery.com/image-augmentation-deep-learning-keras/)
      
## August 2nd, 2016 - Trying to figure out what the error is      
      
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
      
        
I'm fixing a few things that were wrong, and also adding the datasets I've been using for debugging. They each contain different samples of 9 positive and 9 negative images, split into 12:6 training-validation.

  
## July 22nd, 2016 - Debugged code for dataset, added comments; now debugging code for ConvNet

So, there were a few pretty dumb mistakes with the dataset code. I hadn't realised earlier, and thankfully we caught them on time.       
I am currently debugging the code for the ConvNet. We've basically decided to have Keras perform data augmentation at the moment that it selects a mini-batch. To achieve this, we're using the `ImageDataGenerator()` class, which "[generates mini batches with real-time data augmentation](https://github.com/fchollet/keras/blob/master/keras/preprocessing/image.py)".     
         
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
      

   
## July 15, 2016 - Issues with dataset.data_augment()

So apparently, calling dataset.data_augment() for data augmentation by left-right, top-down and angle rotation causes the RAM saturate. We think that the issue might be that we're using .pkl instead of h5py or other files to save the datasets. At the moment, we've only managed to create datasets with 90 degree rotations of the image, a feat which manages to occupy both 70% of the RAM and around 42 gb of memory. Scaling up the dataset is definitely challenging.
There are a few things that we'll be trying to solve this issue, and free memory:
* use h5py to save data augmented files;
* figure out where we might be saving intermediate lists that occupy space on RAM;
* bypass creating useless lists;

So, I think that for the time being, we'll work with the dataset output from Djoin(). It makes sense, since we'll be working in Keras, which has its own preprocessing and data augmentation tools. We might look into what the issue is with aug() and data_augment() further down the line, but we'll leave it at that for the moment.     

       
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
   

 ##July 12th, 2016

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