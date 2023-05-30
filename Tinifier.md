Auto crops, resizes, and drops the quality of an image to be good for the website

# Requirements (Install with pip)

* Tinify - [https://tinypng.com/developers/reference/python](https://tinypng.com/developers/reference/python)

* PILLOW - [https://pypi.org/project/Pillow/](https://pypi.org/project/Pillow/)

# To setup:
* In the folder containing tinifier.py, make sure there's two empty folders:
    * Raw
    * Organized
* Make sure there's API keys in the tinyKeys.txt file (Create this in the same folder as tinify.py if it doesn't exist), you can make multiple accounts and put multiple keys in if you start hitting the limit of tinify free

# To Use:
* Run script in terminal
* Enter number of resolutions you want to resize the image to (Eg if you want each image to have a 100x150 and 200x300 version, enter 2)
* Enter X resolution
* Enter Y resolution
* Repeat for number of resolutions wanted
* Enter name of the (newly created) folder to move handled images to
* Wait
The images will then be cropped to the inputted resolution(s), renamed with the resolutions in the filename, and moved to a named directory (Which should automatically open on windows, will probably crash on other platforms)
