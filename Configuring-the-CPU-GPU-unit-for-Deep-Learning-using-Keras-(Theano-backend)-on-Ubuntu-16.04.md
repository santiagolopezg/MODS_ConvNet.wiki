Note: this assumes you're starting from a clean Ubuntu 16.04 install. It will involve installing:       
    
* git;
* cuDNN v.5 (5005);
* [CUDA 8.0](http://developer.download.nvidia.com/compute/cuda/8.0/secure/Prod2/docs/sidebar/CUDA_Installation_Guide_Linux.pdf?autho=1489003123_7dab55f4444aac84d477869eb4cf5f05&file=CUDA_Installation_Guide_Linux.pdf);
* NVIDIA Drivers (v. 375.26); 
* Anaconda2 4.4.7;
* [Theano](http://deeplearning.net/software/theano/install_ubuntu.html#install-ubuntu) 
* Theano's libgpuarray backend;
* The latest Keras release;          
                
... and a few other things. I've linked documentation to these steps, and will link to other very useful posts I found. 

Useful links:
* [How to install CUDA toolkit and cuDNN for deep learning](http://www.pyimagesearch.com/2016/07/04/how-to-install-cuda-toolkit-and-cudnn-for-deep-learning/)
* [Introduction to Python Deep Learning with Keras](http://machinelearningmastery.com/introduction-python-deep-learning-library-keras/)
* [Configuring Theano For High Performance Deep Learning](http://www.johnwittenauer.net/configuring-theano-for-high-performance-deep-learning/)
             
-----      
             
### 1. Clean Install Ubuntu (16.04)     

### 2. Run the following code to get Ubuntu up to date and install useful packages:  
      
`sudo apt-get update`        
`sudo apt-get upgrade`    
`sudo apt install python-pip`             
`sudo apt-get install build-essential cmake git unzip pkg-config  `         
`sudo apt-get install libopenblas-dev liblapack-dev`        
`sudo apt-get install linux-image-generic linux-image-extra-virtual`        
`sudo apt-get install linux-source linux-headers-generic`        
`sudo apt-get install gfortran`      
`sudo apt-get autoremove `     

### 3. Install and configure Git:  

`sudo apt-get install git`       
       
To configure your account:        
`git config --global user.name 'your name'`       
`git config --global user.email youremail@somewhere.com`        
      
### 4. Download and install CUDA 8.0       
                    
Start by downloading the CUDA 8.0 [from the webpage](https://developer.nvidia.com/cuda-downloads). It's a rather large file (1.4 gb), so it might take a while.
Once you have the .run file, you have to disable certain possible kernel drivers that interfere with the NVIDIA kernel driver:

`sudo nano /etc/modprobe.d/blacklist.conf `        
and add the following lines (better safe than sorry):       
`blacklist amd76x_edac `      
`blacklist vga16fb `      
`blacklist nouveau `      
`blacklist rivafb `      
`blacklist nvidiafb `      
`blacklist rivatv`     
`options nouveau modeset=0`      
`alias nouveau off`     
`alias lbm-nouveau off`       
      
Then, exit, saving the file; update the initial RAM filesystem, followed by rebooting:

`echo options nouveau modeset=0 | sudo tee -a /etc/modprobe.d/nouveau-kms.conf`     
`sudo update-initramfs -u`      
`sudo reboot`     

After reboot, don't log in, and alt+control+F3: 
            
`sudo service lightdm stop `        
`cd path/to/cuda_8.0.61_375.26_linux.run`       
`sudo sh cuda_8.0.61_375.26_linux.run`               
`sudo reboot`   
     
When that's done, we have to add our CUDA path to the .bashrc configuration:       

`nano ~/.bashrc`       
     
and add in the following lines:     
         
`#CUDA toolkit`       
`export CUDA_HOME=/usr/local/cuda-8.0`        
`export LD_LIBRARY_PATH=${CUDA_HOME}/lib64:$LD_LIBRARY_PATH`       
`export PATH=${CUDA_HOME}/bin:${PATH}`   
`export LIBRARY_PATH=/usr/local/cuda/lib64`    
      
To make this edit effective, we need to source the file:      
      
`source ~/.bashrc`       
       
### 5. *Somewhat optional*: Download and install cuDNN v5 (for CUDA 8.0, linux)       
       
Now, downloading cuDNN requires [signing up for an account at NVIDIA](https://developer.nvidia.com/rdp/cudnn-download). It takes a few minutes, but is well worth it.      
Once you reach the downloads page, agree to the Terms (check the box) and select *Download cuDNN v5 (May 27, 2016), for CUDA 8.0*. Click on *cuDNN v5 Library for Linux*, and the download will start.      
When the download is done:      
     
`cd path/to/cudnn-8.0-linux-x64-v5.0-ga.tar`         
`tar -xvf cudnn-8.0-linux-x64-v5.0-ga.tar`      
`cd cuda`      
`sudo cp lib64/* /usr/local/cuda/lib64/`       
`sudo cp include/* /usr/local/cuda/include/`      
      
This will move all the necessary files to their corresponding places.      
          
To check all is in place, you can do check `nvidia-smi`, which will give you a summary of the installed Drivers and other important info that we can check on later.    
     
With this done, we can now install Anaconda, and the other cool stuff!       
       
### 6. Download and install Anaconda     
     
Fetch the file:     
    
`wget http://repo.continuum.io/archive/Anaconda2-4.3.0-Linux-x86_64.sh`      
     
and install Anaconda:     
     
`bash Anaconda2-4.3.0-Linux-x86_64.sh` 
      
To use Anaconda, you'll need to either open a new terminal or reboot (if install via command line).          
              
Before installing Theano, we have to make sure certain packages are available and installed correctly:     
     
`sudo apt-get install g++ python-dev python-nose`      
`conda update conda`      
`conda update anaconda`      
`conda install pydot`      
     
### 7. Install and configure Theano      
     
Now, you have a number of choices for [installing Theano](http://deeplearning.net/software/theano_versions/dev/install_ubuntu.html#install-ubuntu). You can install the latest stable version (`pip install Theano[test, doc]`); install the Bleeding-Edge dev version (`pip install --no-deps git+https://github.com/Theano/Theano.git#egg=Theano`) or install the Developer version (`git clone git://github.com/Theano/Theano.git` -> `cd Theano` -> `pip install --no-deps -e .`). Read the docs for more info about what installation best suits your needs.            
           
We'll stick with the bleeding-edge install. This means we'll follow the documentation:    
    
* Install additional packages:      
       
`conda install numpy scipy mkl nose sphinx pydot-ng`        
      
Before actually installing Theano, let's configure a useful little file. `cd` to your home directory and:        
     
`nano .theanorc` --> in this file, you'll write the following:      
        
`[global]`        
`device = cuda`          
`floatX = float32`         
         
`[blas]`       
`ldflags = -L/usr/local/lib -lopenblas`        
          
`[nvcc]`       
`fastmath = True`      
         
`[cuda]`        
`root = /usr/local/cuda-8.0/`     
   
Close the file, and then run the install command:     
     
`pip install --no-deps git+https://github.com/Theano/Theano.git#egg=Theano`      
        
Next, we have to install the libgpuarray. We'll use the instructions found [here](http://deeplearning.net/software/libgpuarray/installation.html#step-by-step-install).      
First, download libgpuarray:    
   
`git clone https://github.com/Theano/libgpuarray.git`    
      
Then, perform the installation:      
          
`cd libgpuarray`       
`mkdir Build`      
`cd Build`     
`cmake .. -DCMAKE_BUILD_TYPE=Release`      
`make`     
`sudo make install`      
`cd ..`     
`python setup.py build`     
`python setup.py install`      
`cd ..`     
`sudo ldconfig`     
     
I advise you to reboot at this point.       
      
Now, we're ready to install Keras!     
       
### 8. Install Keras (and configure backend)      
   
To install Keras, first clone the Github master branch:    
    
`git clone https://github.com/fchollet/keras.git`    
    
Then install it:     
  
`cd keras`    
`python setup.py install`     
      
Now, a terminal and run Python, and import Keras:      
    
`python`     
`>>> import keras`     
     
It'll give you an error, saying that it can't find tensorflow. That is because I use Theano as a backend for Keras. It is not used as default, so unless you have Tensorflow configured, you should [switch backends](https://keras.io/backend/). To do so, change the `keras.json` config file:    
     
`nano ~/.keras/keras.json`    
     
The default looks like this:      
      
`{`
`    "image_dim_ordering": "tf",`    
`    "epsilon": 1e-07,`       
`    "floatx": "float32",`     
`    "backend": "tensorflow"`      
`}`     
    
Change `"image_dim_ordering": "tf"` to `"image_dim_ordering": "th"`, and `"backend": "tensorflow"` to `"backend": "theano"`.  Now, open a terminal and try importing Keras again. That's it! Just to recap, you now have:     
        
* git installed, and your account configured;
* cuDNN v.5 (5005) installed;
* CUDA 8.0 installed;
* NVIDIA Drivers (v. 375.26) installed; 
* Anaconda2 4.4.7 installed;
* The latest Theano release installed, along with its dependencies;
* Theano's libgpuarray backend configured;
* The latest Keras release installed.         
     
All that's left is to start writing your code. I'd advise to start off by playing around with the [cool examples implemented in Keras](https://keras.io/applications/). Have fun!      
       
SLG    



