# Code

1. High-Speed LBP Face Recognition System - Matlab source code  
   [https://www.linkedin.com/pulse/high-speed-lbp-face-recognition-system-matlab-source-luigi-rosa](https://www.linkedin.com/pulse/high-speed-lbp-face-recognition-system-matlab-source-luigi-rosa)

2. FACE RECOGNITION HOMEPAGE

   [http://www.face-rec.org/source-codes/](http://www.face-rec.org/source-codes/)

3. simple code example

   ```
   clear all
   clc
   %Detect objects using Viola-Jones Algorithm

   %To detect Face
   FDetect = vision.CascadeObjectDetector;

   %Read the input image
   I = imread('/home/yzbx/Pictures/HarryPotter.jpg');

   %Returns Bounding Box values based on number of objects
   BB = step(FDetect,I);

   figure,
   imshow(I); hold on
   for i = 1:size(BB,1)
       rectangle('Position',BB(i,:),'LineWidth',5,'LineStyle','-','EdgeColor','r');
   end
   title('Face Detection');
   hold off;
   ```

4. Implements face recognition algorithms for MATLAB/GNU Octave and Python.

   [https://github.com/bytefish/facerec](https://github.com/bytefish/facerec)



