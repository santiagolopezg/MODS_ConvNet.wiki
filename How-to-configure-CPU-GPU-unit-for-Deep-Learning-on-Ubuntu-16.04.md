Note: this assumes you're starting from a clean Ubuntu 16.04 install. It will involve installing:
+ Git
+ Anaconda
+ NVIDIA Drivers (they're packaged with CUDA 8.0 - more on this below)
+ [CUDA 8.0](http://developer.download.nvidia.com/compute/cuda/8.0/secure/Prod2/docs/sidebar/CUDA_Installation_Guide_Linux.pdf?autho=1489003123_7dab55f4444aac84d477869eb4cf5f05&file=CUDA_Installation_Guide_Linux.pdf) + cuDNN
+ [Theano](http://deeplearning.net/software/theano/install_ubuntu.html#install-ubuntu) 
+ Keras         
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

After reboot, don't log in, and alt+control+F2: 
            
`sudo service lightdm stop `        
`cd path/to/.runfile`      
`sudo chmod +x `      
       
or `sudo sh cuda_8.0.44_linux.run`             

       
`mkdir installers`     
``sudo ./ -extract=`pwd`/installers`` (note the `` `pwd` `` !!!!)     
`sudo ./`        
`sudo ./NVIDIA-Linux-x86_64-.run`      
`modprobe nvidia`     
`sudo ./cuda-linux64-rel-.run`      
`sudo ./cuda-samples-linux-.run`      
`sudo reboot`     
            




