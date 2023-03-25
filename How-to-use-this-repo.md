# JPEG to SVG Conversion using OpenCV and svgwrite

This Python script converts a JPEG image to an SVG file and make it black and white using OpenCV and svgwrite libraries. It is designed for storing signatures virtually for people to use when signing agreements and contracts.

## Dependencies

- cv2 (OpenCV)
- numpy
- svgwrite

These dependencies can be installed using pip, for example:
`pip install opencv-python numpy svgwrite`

## Example
The script can be used in the terminal, for example:
`python main.py input.jpeg output-file`

## Functionality

The `jpeg_to_svg` function takes two arguments: the path to the input JPEG file and the path to the output SVG file. 

- It loads the JPEG image using OpenCV and converts it to grayscale.
- It inverts the grayscale image to make the black pixels white and vice versa.
- It applies a threshold to the image to make it black and white.
- It finds the contours in the black and white image using OpenCV's `findContours` function.
- It creates an SVG drawing using the svgwrite library and draws each contour as a black path on the drawing.
- It saves the SVG file using the svgwrite library.

The script takes input arguments from the command line and calls the `jpeg_to_svg` function with the appropriate arguments.