##13.07.2016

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
