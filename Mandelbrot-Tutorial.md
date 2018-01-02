<!-->TODO make a list of all the subtopics</!-->

# Sections
1. [Overview of building a distribuPy project](#Overview)
2. [Building the project without distribuPy](#Building_without_distribuPy)
3. [Transitioning to multi-processing](#Transitioning_to_multi-processing)
4. [Understanding distribuPy](#Understanding_distribuPy)
5. [Building the project with distribuPy](#Building_with_distribuPy)
6. [Review](#Review)


<div id="Overview"></div>
<h2>Overview of building a distribuPy project</h2>

In this tutorial we will walk through the process of creating a distribuPy project. The example project we will be building will be a program to generate [mandelbrot](https://en.wikipedia.org/wiki/Mandelbrot_set) images. I've chosen this for our example because the task is extremely parallelizable, since each pixel in the image is independently calculated. Also it gives a visually interesting outcome to show =P.

First we will write the code using only one process and without the distribuPy networking. Then we will transition this code to use multi-processing. This helps us define how we want the work to be divided. Then we will analyze our code and understand where each part belongs in the distribuPy framework. Finally we will put our code in the distribuPy framework and see the final product.

You can find all of the code from this tutorial [here](https://github.com/houstonlucas/distribuPy/tree/master/Examples/Mandelbrot). 

<div id="Building_without_distribuPy"></div>
<h2>Building the project without distribuPy</h2>

The first thing that we want to do is build the project without distribuPy and then transfer it into the distribuPy framework. This isn't necessary for all projects, but it will be helpful for the first few projects to first know the project works without distribuPy before trying to distribute the computation. So here we'll do a quick overview of building the basic project.

First we will import the Image class from PIL for image manipulation. We will also create a class that defines where in the set we are centered and how large of an area we are viewing.


```python
#!/usr/bin/python
from PIL import Image

# Contains the information for our image's location, and size.
class Window:
    def __init__(self, pos, size):
        self.x, self.y = pos
        self.w, self.h = size
        self.left = (self.x - self.w/2.0)
        self.right = (self.x + self.w/2.0)
        self.top = (self.y - self.h/2.0)
        self.bottom = (self.y + self.h/2.0)
```

Next we will define some functions that will act as helpers for the Mandelbrot class.

```python
# Maps a value from one coordinate system to another. Used to translate
# pixel coordinates to coordinates in the complex plane.
def bound(val, oldMin, oldMax, newMin, newMax):
    oldDiff = float(oldMax-oldMin)
    newDiff = float(newMax-newMin)
    val = newMin + newDiff*((val-oldMin)/oldDiff)
    return val

# Linearly interpolates between start and end with n intermediate points.
def transition(start,end,n):
    diff = [ (end[i]-start[i])/float(n) for i in range(len(start))  ]
    colors = []
    for i in range(n+1):
        # Adds diff*i to the start to get the i-th color as float values
        nextColorF =  map(sum,zip(start,scale(diff,i)))
        # Convert each element to an integer and put the result in a tuple
        nextColor = tuple(map(int,nextColorF))
        colors.append(nextColor)
    return colors

#Scales every item in arr by s
def scale(arr,s):
    return [ a*s for a in arr ]
```

Now we will define the Mandelbrot class. Starting with the constructor and a quick wrapper around the save function from PIL.
```python
class Mandelbrot:
    # Defining some internal variables
    def __init__(self, pos, size, resolution):
        self.w, self.h = size
        self.x, self.y = pos
        self.rx, self.ry = resolution
        self.palette = self.createColorpalette()
        self.numColors = len(self.palette)-1
        self.window = Window(pos,size)

        # Parameters for nesting images
        self.zoomDepth = 10 # Number of images to generate
        self.nestingFactor= 2.0 # Scale factor between images
        self.baseName = "Mandelbrot"
        self.imageNames = []
        self.info = '"numImages":{}, "imageNames":{}, "nestingFactor":{}'

        self.img = Image.new('RGB', resolution)
        self.pixels = self.img.load()

    def save(self, fName):
        self.img.save(fName)
```
This chunk of code calculates the value of a pixel. This is heavily based on the pseudo-code found [here](https://en.wikipedia.org/wiki/Mandelbrot_set#Escape_time_algorithm). In a very rough sense we are measuring how fast points diverge and coloring them differently based on how quickly they diverge.
```python
    # Iteratively put our point through a process until it diverges or we give up.
    def getPixelValue(self, pixel, window, maxItters):
        startX = bound(pixel[0], 0.0, self.rx, window.left, window.right)
        startY = bound(pixel[1], 0.0, self.ry, window.top, window.bottom)
        x, y = 0.0, 0.0

        itteration = 0
        while(x*x + y*y < 2*2 and itteration < maxItters):
            t = x*x - y*y + startX
            y = 2.0*x*y + startY
            x = t
            itteration += 1
        return itteration
```

To generate an image we will iterate over every pixel, calculating its value and placing it in the image.
```python
    # Iterate over each pixel and calculate it's color.
    def generateImage(self):
        for xi in range(self.rx):
            for yi in range(self.ry):
                color = self.getPixelValue((xi,yi), self.window, self.numColors)
                self.pixels[xi,yi] = self.palette[color]
```

This function zooms into the next spot of the image to be generated.
```python
    # Prepares the height, width, and window variables for the next image.
    def setNextNestParamaters(self):
        self.w /= self.nestingFactor
        self.h /= self.nestingFactor
        self.window = Window((self.x,self.y), (self.w, self.h))
```

This functions writes out an info file so that the viewer program can reconstruct the images into a zoom-able form.
```python
    #Writes out a json file for the viewer program.
    def writeInfoFile(self,):
        f = open(self.baseName + "Info.json","w+")
        info = self.info.format(self.zoomDepth, self.imageNames, self.nestingFactor)
        #The brackets have to be added after the format funciton above.
        f.write('{'+info+'}')
```

This function then actually generates and saves our image and info files.
```python
    # Loops creating each nested image, saving them and then writes an info file,
    # that the viewer program uses to stitch the images back together.
    def generateNestedImages(self):
        for i in range(self.zoomDepth):
            print("Starting image {}".format(i))
            self.generateImage()
            self.save(self.baseName + str(i) + ".png")
            self.setNextNestParamaters()
        self.writeInfoFile()
```

Next we define the color palette used to draw the image.
```python
    # Red to blue to green to red cycling several times.
    def createColorpalette(self):
        blue = (0,0,255)
        red = (255,0,0)
        green=(0,255,0)
        numCycles = 4
        palette = transition(red,blue,55)
        for i in range(numCycles):
            palette += transition(blue,green,55)
            palette += transition(green,red,55)
            palette += transition(red,blue,55)

        palette[-1] = (0,0,0)
        return palette
```

Finally we actually generate and save the images and the info file.
```python
# Defining the position, size and resolution of our image.
pos =  (-1.2565580000563,   -0.03000038246265)
size = [0.0009, 0.0009]
resolution = (2**10,2**10)
mandelbrot = Mandelbrot(pos,size,resolution)
print("Starting")
mandelbrot.generateNestedImages()
print("Finished!")
```

Running this will generate 10 images that you can then use the [viewer program](https://github.com/houstonlucas/distribuPy/blob/master/Examples/Mandelbrot/viewer.py) to see the images stitched together where you can zoom in and out of the image.

The code however takes a very long time to generate a moderate amount of even medium quality images. Timing the generation of 10 images at 1024x1024 using an i7-4510U CPU @ 2.00GHz gave the following results:
```
real    14m20.008s
user    14m19.272s
sys      0m0.104s
```
Let' see how much speed-up we can gain from parallelizing it in the next section.

<div id="Transitioning_to_multi-processing"></div>
<h2>Transitioning to multi-processing</h2>
In this section we will transition the code from the previous section to use multi-processing. For the sake of brevity we will only going to cover the functions that are changed between versions. A brief overview is that we divide the image into tiles, we then create one process per tile that calculates that portion of the image. We then take all of the answers from the different processes and place them in the image.


First we import the necessary parts of the multiprocessing module so that we can create new processes and use the Array class to share data between them.

```python
from multiprocessing import Process, Array
```

Inside of the Mandelbrot constructor we add the following code to define how many tiles we have in the grid. Here we define a 2x2 tiling. This means that there will be 2x2=4 processes computing the data, since each tile is assigned a process.
```python
        # The division of tiles
        self.divs = (2,2)
```

Next we re-purpose the generateImage function to create the processes and assign them each a tile of the image to compute. The function then waits for each process to finish before integrating all of the answers into the image.
```python
    # Create one process per tile, using this process for the last tile.
    def generateImage(self):
        processes = []
        array = Array('i', range(self.rx*self.ry))
        lastItemId = self.divs[0] - 1, self.divs[1] - 1
        for x in range(self.divs[0]):
            for y in range(self.divs[1]):
                if (x,y) == lastItemId:
                    break
                p = Process(target=self.generatePartialImage,
                                     args=( (x,y), array ))
                processes.append(p)
                processes[-1].start()
            if lastItem:
                break
        # Have this process take the last tile.
        self.generatePartialImage( (x,y), array )
        
        # Wait for all processes to finish.
        for p in processes:
            p.join()

        # Fill the pixels into the image.
        for xi in range(self.rx):
            for yi in range(self.ry):
                colorIndex = array[yi*self.rx + xi]
                self.pixels[xi,yi] = self.palette[colorIndex]
```

We also create a generatePartialImage function to our Mandelbrot class that will calculate a single tile. This is the function that each of our processes is executing.
```python
# Iterate over each pixel in a tile and calculate it's color.
    def generatePartialImage(self, frameid, array):
        px,py = frameid
        nx,ny = self.divs
        # Calculate resolution of this tile.
        dx = self.rx/nx
        dy = self.ry/ny
        # Iterate over only the pixels in this tile.
        for xi in range(px*dx, ((px+1)*dx)):
            for yi in range(py*dy, ((py+1)*dy)):
                color = self.getPixelValue((xi,yi), self.window, self.numColors)
                array[yi*self.rx + xi] = color
```

Timing this code generating the same number and size of images on the same hardware we get the following result:

```
real    10m41.654s
user    36m12.432s
sys      0m0.804s
```

This is 72% of the runtime of the original program. This is a significant improvement over the original.

Next we will be looking at the general framework of distribuPy and what you need to define to distribute your computation across a network.

<div id="Understanding_distribuPy"></div>
<h2>Understanding distribuPy</h2>

In this section we'll cover the functions and files that you need to define for distribuPy to distribute your computation. Over all you need to define 7 functions on the server side and at least 1 on the client side. These functions help distribuPy distribute and re-collect and integrate your computations.


<h3>Server Side Definitions</h3>
There are seven server side functions that you have to define to distribute and recollect computations. To use distribuPy you create a server object that inherits the DistributedTaskManager class. The seven functions that you need to define are methods for this class. Here I show the functions as shown in the distribuPy source code to discuss what each function's purpose is.


DistribuPy models all distributed computation as a "simulation" that is composed of several "repetitions". Naturally the first thing we should define then is what those mean. The simulation is the end goal of your entire computation, while repetitions are simply iterative steps taken towards that end. To define when these end simply return a bool corresponding to the name of the function.
```python
    # User defines when a repetition is finished.
    def isRepetitionFinished(self,):
        raise NotImplementedError

    # User defines when the simulation is finished.
    def isSimulationFinished(self,):
        raise NotImplementedError
```


DistribuPy sends 'jobs' to the clients, where each job is a collection of 'tasks'. Each task is a description of a computation to be performed by the client. To define this for distribuPy you create a [generator](https://wiki.python.org/moin/Generators) that returns the tasks. #TODO the task must have a special form.
```python
    # User defines how the given task is broken up, yielding tasks to be sent
    # to a client.
    def taskGenerator(self):
        raise NotImplementedError
```

When distribuPy has seen that you've determined a repetition is finished by the isRepetitionFinished function, the functions resetResponses and setNextRepetition are called. These, as their names imply, reset the responses received by the clients, and perform any modifications to local variables before the next repetition begins.
```python
    # User defines what reseting the responses entails.
    # Note: This function is called at the begining of each repetition.
    def resetResponses(self):
        raise NotImplementedError

    # User defines how to prepare for the next repetition.
    # Note: This function is called at the beginning of each repetition.
    def setNextRepetition(self):
        raise NotImplementedError
```

When the server has received a response from a client the server will run the recordResponse function. This function is an opportunity to peek at the response and determine if it needs to be recorded or if it should be discarded. If the response should be recorded then you can append it to the jobBuffer using the responseLock.
```python
    # User defines how to record a response that comes back from a client.
    # this entails putting something into the jobBuffer for the recordJob
    # function to use at a later time.
    def recordResponse(self, task, response):
        raise NotImplementedError
```

Finally we need to define what happens to the job responses that have been placed in the jobBuffer. This is generally where the actually integration of responses into a coherent form happens.
```python
    # User overwrites this function to define what it means to record a job,
    # these jobs are being pulled out of the jobBuffer which is populated by
    # the recordResponse function that the user overwrites.
    def recordJob(self):
        raise NotImplementedError
```

<h3>Client Side Definitions</h3>

Now we will cover the code that needs to be defined for the client side. Since distribuPy has a [client](https://github.com/houstonlucas/distribuPy/blob/master/distribuPy/client.py) script that manages the connection and breaks the job into tasks we only need to define what a client does when they receive tasks. This is done by creating a ClientCode.py file. This file needs to have a slightly altered structure from a standard python file. Specifically the first line needs to be a python list containing the objects defined in the remainder of the file. The second line must contain only 
```CLIENTDELIM```
 and nothing else. This is tedious and will probably be removed in later versions of distribuPy, but for now it is required. The remainder of the file contains the functions that are needed to perform the desired computation. One oddity of the way this file is defined is that these functions need to be treated as though they are part of a class, meaning they should all take at least the argument self. This is because the client object interprets this code and attaches these functions to itself so they do become methods for that object. There must be one function named 'task' that takes a parameter that is a collection of tasks defined by the taskGenerator. The task function then performs the desired computation and returns the result.

<div id="Building_with_distribuPy"></div>
<h2>Building the project with distribuPy</h2>

<div id="Review"></div>
<h2>Review</h2>
