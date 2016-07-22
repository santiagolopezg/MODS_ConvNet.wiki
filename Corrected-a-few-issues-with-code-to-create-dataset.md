### July 21st, 2016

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