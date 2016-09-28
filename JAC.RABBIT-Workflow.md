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

What ever image frame edge the black strip is placed in will become the bottom edge of the final image. For example in the below screen shot, the left image is the RAW image capture with the black strip on the left image frame edge. Once the final output file is produced you can see that the left edge of the RAW image file has now become the bottom edge of the final output image:

![Auto Rotate Before and After](https://github.com/josephaaroncampbell/JAC.RABBIT/blob/master/readMeGRFX/autoRotateBeforeAfter.png?raw=true)

##CALIBRATE COLOR and TONE RESPONSE

2. Back in the Digital Photo Professional 4 window:  
1. In the top right under ‘Camera Control’  
h. Press the ‘Live View’ button to bring up the live view  
i. Position a transparent color target squarely in the image frame  
j. Focus the Lens on the color target.  
k. Press the large Circular Button to capture an image  
l. The image will appear in the middle of the DPP window  
4. Under the ‘Histogram’ panel  
a. When moving the mouse through the image preview the RGB data will be reported in the bottom left of the histogram panel  
b. After photographing a color target object , read the white RGB and black RGB values and using EOS Utility adjust your camera exposure and recreate the image until those values are within 2-3 points of their respective expectations
5. Under the ‘Tools’ pallet there is a ‘Perform Basic Adjustments’ tab:  
a. Under ‘White balance adjustment’ select the eyedropper tool  
b. select a middle grey from the color target object  
c. ensure that all other adjustments are off and zeroed out  

##CREATE FLATFIELD CORRECTION

5. Once the white balance and exposure are correct create the flat field correction file :  
1. Remove the color target from the image frame  
2. Ensure that the black auto rotate indicators are not present in the image frame  
3. Switch the camera lens to manual control and rotate the focus ring to put the image out of focus to hide dust and scratches on the table surface  
4. Produce a capture of the light table   
a. Ensure that the light table surface is empty and clear of any objects  
b. Ensure that the exposure of the bare light table is 2  one-third stop increments brighter than the correct exposure found with the color target  
5. Go to the master folder where the raw image file was saved  
6. Rename the raw image of the light table to ‘flatfield’, all lower case. So the file should now be ‘flatfield.cr2’  
7. Double click the ‘flatfield.bat’ file to create the ‘flatfield.tif’ image.   
8. Move the ‘flatfield.tif’ image file to the ‘Source’ folder  
9. Place the color target into the image frame and use it to refocus the camera lens  


##RESET AND COMPLETE DIGITIZATION

6. Exit out of ‘Remote Shooting’ in Digital Photo Professional’ (DPP)  
7. Re-Enter ‘Remote Shooting’ and   
1. Select the ‘Source’ folder created by the ‘Setup.bat’ file as the destination  
2. Leave the file naming as is.  
8. Within the master folder, double click the ‘jacRabbit.bat’ file to start the conversion monitoring script.   
9. The ‘jacRabbit.bat’ command prompt will open and ask for:   
a. Is the photographic media's emulsion UP (facing camera) or DOWN? Yes or No.   
b. The raw file type of your camera (ex: cr2, nef, orf.. )    
c. The file type of the flatfield correction file (ex: cr2, dng, .tif..)    
d. The output DPI for the final tiff image  (ex; 300, 600, 1200...)  
e. The White level limit (%) (ex: 100%, 97%, ...)  
f. The Black level limit (%) (0%, 2%, ...)  
g. The output Gamma (ex: 1.0, 2.2, 2.4...)    
h. The prefix if any for the sequential naming structure ( ex SDN-, ICHI-, hb, DN- ..._)    
i. The starting number for the sequential naming ( ex 1, 85000, 27, etc)    
j. The sequential filename increment (ex: 1, 2, 5 ...)    
k. Do you want a color target reference (‘yes’ or ‘no’). This will either add or not add  a color reference to the final image. This reference is converted to the output dpi of the final ‘.tiff’ image making it always One inch. It serves as a reference of scale and tonal range as compared to the object being digitized. Here is an example without and with:  

![With and Without Target](https://github.com/josephaaroncampbell/JAC.RABBIT/blob/master/readMeGRFX/withTarget.png?raw=true)   

7. Now produce photography for each negative using the correct exposure and framing.  
8. The ‘jacRabbit’ batch file will convert each new raw image file in ‘source’ into a final tiff image and save them to the ‘output’ folder as they are produced while also moving the edited raw images into the ‘raw’ folder once converted.  
9. To change the naming structure during production, you simply close the command prompt for ‘jacRabbit.bat’ and restart the batch file.   


##SHUTDOWN AND BACKUP IMAGE FILES
1. When photography is complete: 
2. Exit out of DPP and power off the tethered camera
3. Connect the laptop to the internal network via WIFI or Ethernet cable
4. Copy the new digital images in the ‘output’ and ‘raw’ folder to a working folder on the server.
5. You may now delete any and all files in the source ‘master’ folder on the laptop.



