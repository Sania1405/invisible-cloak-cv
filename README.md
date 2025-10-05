# Invisibility Cloak with OpenCV
## Overview
This project uses OpenCV to create a real-time "invisibility cloak" effect. It works by detecting a specific color (red in this case) and replacing that part of the video stream with a static background image, creating the illusion that the object is invisible. The process involves capturing a background, then detecting the colored object in subsequent frames and overlaying the background image on top of it.

## Requirements
To run this project, you'll need a machine with a working webcam and sufficient processing power.

Software
Python 3.x

OpenCV library

NumPy library

You can install the required Python packages by running the following command:

pip install opencv-python numpy

## Installation
Download the Code: Download the Python script file (.py) to your local machine.

Install Dependencies: Open a terminal or command prompt, navigate to the directory where you saved the file, and run the pip install command listed in the Requirements section above.

## Usage
Run the Code: Execute the Python script from your terminal:

python your_script_name.py

Replace your_script_name.py with the actual name of your Python file. A new window titled "INVISIBLE MAN" will appear, displaying the output.

Capture the Background: When you first run the script, it will capture a background image for a few seconds. Make sure you are not in the frame during this time.

Stand in Front of the Camera: Once the background is captured, stand in front of the camera with your red-colored object. The script will then replace the red area with the saved background.

Quit the Program: Press any key on the keyboard to exit the program.

## Troubleshooting
Import Errors: If you see an ImportError, make sure you have installed both opencv-python and numpy correctly. You can try reinstalling them using pip.

Video Capture Issues: If the cv2.VideoCapture(0) line doesn't work, it may be because your webcam is not detected as device 0. You can try changing the value to 1, 2, or another number until you find the correct one for your system.

Color Detection Issues: The code is set to detect a specific range of red in the HSV color space. If your object's color isn't being detected properly, you may need to adjust the lower_red and upper_red values in the code.

Frame Flipping: The np.flip lines are used to correct the mirror-like effect of the webcam. If your output looks strange, you can try commenting out these lines.

## License
This project is licensed under the MIT License.

