Tutorial para instalar Keras en Ubuntu. Keras es una librería de alto nivel para la implementación de redes neuronales, escrita en Python y ejecutable sobre TensorFlow y Theano.    
Si quieres instalar Theano, junto con los drivers Nvidia y el Cuda Toolkit, puedes referirte a [este enlace](https://github.com/santiagolopezg/MODS_ConvNet/wiki/Walkthrough-installing-Nvidia-Drivers-and-Cuda-Toolkit/).
      
-----       

##1. Instalar Anaconda
Entra a la [página de Continuum.io](https://www.continuum.io/downloads), y descarga la versión más reciente de Anaconda - La versión más reciente es la 4.2.0.    
Después de descargarla, instala Anaconda (por ej., el release 2.5.0 para Python 2.7):     
`bash Anaconda2-2.5.0-Linux-x86_64.sh`   
Es importante instalar Anaconda antes de instalar Theano y Keras, por que estas librerías tienen dependencias como Numpy of Scipy que vienen con la instalación de Anaconda.      
     
##2. Instalar Theano      
La instalación puede realizarse por Anaconda, o por pip.
+ instalación por Anaconda:          
`conda install theano`      
`conda update theano `     
      
+ instalación por pip:      
`pip install Theano`    
     
Para actualizar Theano sin sus dependencias, puedes simplemente ejecutar el comando:     
`sudo pip install --upgrade --no-deps theano`      
Para actualizar Theano a su versión "bleeding edge":    
`pip install --upgrade --no-deps git+git://github.com/Theano/Theano.git`    
       
##3. Instalación de Keras    
`cd` al home directory, y:    
`git clone https://github.com/fchollet/keras.git`       
luego, `cd keras/` y `python setup.py install`      
     
Si quieres actualizar Keras, puedes `cd keras/` y `git pull`, y finalmente `python setup.py install`.
       
Si todo va bien, estarán los archivos funcionales de keras y theano en:    
`~/{usuario}/anaconda2/lib/python2.7/site-packages/{keras y theano}/`     
Esto es importante por que te permitirá editar los archivos `.py` de keras, e implementar tus propias funciones o modificar las funciones de keras, y tenerlas en tu environment de Anaconda. Este environment será llamado cuando entres al terminal y llames tu script python. 
    
## usar Keras con el backend de Theano    
Para usar Theano como backend, anda a tu directorio home, y busca este archivo:       
`~/.keras/keras.json`       
Ábrelo en nano o cualquier editor de texto, y verás algo como esto:         
`{`
    `"image_dim_ordering": "tf",`
    `"epsilon": 1e-07,`
    `"floatx": "float32",`
    `"backend": "tensorflow"`
`}`        
Cambia el 'backend' a 'theano' y 'image_dim_ordering' a 'th', y listo!
           
La forma más sencilla de ver cómo funciona Keras es de correr un ejemplo ya implementado:       
`cd keras/examples/`     
`python cifar10_cnn.py`    
Esto correrá una red neuronal convolucionante sencilla sobre la base de datos de CIFAR10.      
Para mayor información sobre la implementación de redes en Keras, referirse a [esta documentación.](https://keras.io)
