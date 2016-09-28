##SETUP PHYSICAL WORKSPACE

1. Work area should be clean of dirt, grime, or other unwanted elements  
2. Setup will consist of object, object support, camera, camera stand, laptop, tether software, and a light table/box
3. Place the camera on the camera stand or tripod  
4. Using a pitch finder or level, measure the angles parallel between the camera lens and object surface (do not measure on the actual object, measure the table to whatever is supporting the object). Make sure the camera lens matches the angle of the object support surface.  
5. Place laptop nearby on stand or other support surface  
6. Power on both the camera and the laptop  
7. On the camera:  
a. turn off any special white balance  
b. turn off timers and ensure the camera is on ‘single shutter’ mode  
c. turn on AutoFocus for the lens if applicable, otherwise use manual focus  
8. Connect the camera to the usb cable  
9. Connect the opposite end of the usb cable to the computer  


##SETUP DIGITAL WORKSPACE  

1. Once the camera and computer are connected:  
1. Create a master working folder where new image files will be saved by the tether software.  
2. Copy the ‘Setup.bat’, ‘flatfield.bat’, and ‘jacRabbit.bat’ files into the master working folder. These are windows batch files and look as the following:  
 
![Batch File Icons](https://github.com/josephaaroncampbell/JAC.RABBIT/blob/master/readMeGRFX/batchIcons.png?raw=true)

3. Double click on ‘Setup.bat’. This will create all necessary subfolders and files needed to process the images produced during photography. This will include:  
1. Three empty folders : ‘Source’, ‘Raw’, and ‘Output’  
2. Empty Text files: ‘Source’ and ‘Output’  
4. Copy or place a ‘target.tif’ file into the ‘Source’ folder. This is used to create the target reference that’s added to the final ‘.tiff’ file if requested. Ours looks like this:   

![CHM Digital Color Reference Target](https://github.com/josephaaroncampbell/JAC.RABBIT/blob/master/readMeGRFX/target.png?raw=true)
 
5. Open tether software:  
1. Canon : ‘Digital Photo Professional 4 (DPP)’ and EOS Utility  

![Canon Digital Photo Professional 4 and Canon EOS Utility](https://github.com/josephaaroncampbell/JAC.RABBIT/blob/master/readMeGRFX/dppEOSutil.png?raw=true)

##START CAMERA CONNECTION

1. On the left side of the software window will be a file list  
2. Find and select the master folder containing the folders and batch files used for this project.   
3. At the top of the software window press the button “Remote Shooting”  
4. EOS Utility will start and a new window appears:  
1. Destination: Select ‘Current Folder’  
2. You do not need special file naming. Leave this as is.  
3. Press OK in the ‘Specify Remote Shooting Folder’ window  

##SET UP IMAGE FRAME and AUTO ROTATE IMAGE EDGES  
1. Back in the Digital Photo Professional 4 window:  
1. In the top right under ‘Camera Control’  
a. Press the ‘Live View’ button to bring up the live view  
b. Place your object in the image frame and adjust the camera height until there is a sufficient border between the object and the image frame edge.   
c. Focus the Lens on the focal plane of the object  
d. Place the two 6in x 2in black matte board pieces into the Left and Bottom image frame edges  
e. Be sure that only a small sliver of the black matte board pieces are visible in the image frame  
f. Tape the black matte board pieces into place on one edge so as to allow them to be ‘flipped’ over one edge  
g. See below:  

![Black Strip Auto Rotate Horizontal and Vertical Examples](https://github.com/josephaaroncampbell/JAC.RABBIT/blob/master/readMeGRFX/blackHorizontalVertical.png?raw=true)

What ever image edge the black strip is placed in will become the bottom edge of the final image. For example:
![Auto Rotate Before and After](https://github.com/josephaaroncampbell/JAC.RABBIT/blob/master/readMeGRFX/autoRotateBeforeAfter.png?raw=true)
