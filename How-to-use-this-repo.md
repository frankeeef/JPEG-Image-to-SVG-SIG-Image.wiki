## Functionality

The `jpeg_to_svg` function takes two arguments: the path to the input JPEG file and the path to the output SVG file. 

- It loads the JPEG image using OpenCV and converts it to grayscale.
- It inverts the grayscale image to make the black pixels white and vice versa.
- It applies a threshold to the image to make it black and white.
- It finds the contours in the black and white image using OpenCV's `findContours` function.
- It creates an SVG drawing using the svgwrite library and draws each contour as a black path on the drawing.
- It saves the SVG file using the svgwrite library.

The script takes input arguments from the command line and calls the `jpeg_to_svg` function with the appropriate arguments.