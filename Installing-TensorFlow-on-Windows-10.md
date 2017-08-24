I used this in two computers:

1) with GPU => Avell G1565 notebook, Core i7-6700HQ, Geforce GTX 1070, RAM 32GB, Windows 10, SSD 440GB 
1) only CPU => Dell 1564 notebook, Core i5, RAM 8GB, Windows 10, SSD 240GB 

In my Avell, I had already installed python 2.7 + theano + keras + CUDA NVIDIA.   
So **I deleted everything**, just left the CUDA, because this computer has a GTX 1070 video card and **I want to use the GPU**.   

If you have a GTX and need to install the CUDA drivers, download the installer from the site
https://developer.nvidia.com/cuda-downloads

From here I followed the guide of the site https://www.tensorflow.org/install/install_windows


Install Python version 3.5.3, Download the installer from https://www.python.org/downloads/windows/
After the installation, I opened the terminal as administrator (_I tried to open the terminal without being an administrator, Python could not install the tensorflow, non-permission error_).  
Run the command  
`C:\WINDOWS\system32>pip3 install --upgrade tensorflow-gpu` OR  
(But in my Dell, I do not have GPUs, I run the command: `C:\WINDOWS\system32>pip3 install --upgrade tensorflow` ) 

Or, if you have Anaconda, create a environment

`C:\WINDOWS\system32>conda create -n TensorFlow python=3.5`   
`C:\WINDOWS\system32>activate TensorFlow`   
`CUDA 6 C:\WINDOWS\system32>pip install --ignore-installed --upgrade https://storage.googleapis.com/tensorflow/windows/gpu/tensorflow_gpu-1.3.0-cp35-cp35m-win_amd64.whl`   
`CUDA 5 C:\WINDOWS\system32>pip install --ignore-installed --upgrade https://storage.googleapis.com/tensorflow/windows/gpu/tensorflow_gpu-1.2.1-cp35-cp35m-win_amd64.whl`   


![](https://github.com/kabrau/blog/blob/master/images/cmdTF.png)

And finally, I validated the installation

`C:> python `  
`>>>> import tensorflow as tf`  
`>>>> hello = tf.constant('Hello, TensorFlow!')`  
`>>>> sess = tf.Session()`  
`>>>> print(sess.run(hello))`  

![](https://github.com/kabrau/blog/blob/master/images/TFTest.PNG)

If the installation is successful the last line is

'Hello, TensorFlow!'

![](https://github.com/kabrau/blog/blob/master/images/TFTest2.PNG)

**You are ready to write codes in TensorFlow on Windows !!!**

Se não funcionar, pode rodar [tensorflow_self_check.py](https://github.com/kabrau/blog/blob/master/scripts/tensorflow_self_check.py) para fazer uma verificação
Retirado de: https://gist.github.com/mrry/ee5dbcfdd045fa48a27d56664411d41c
