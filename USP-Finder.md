
Goes through a list of courses and gets the USPs then outputs them to a csv
***




## Requirements
* BeautifulSoup - pip install beautifulsoup4

## To Set Up
Enter a list of URLs into links.txt (Put links.txt in the same folder as redirectChecker.py)
One URL per-line, with https:// included

Make sure averagetime.txt has a number in it, if the file doesn't exist just create it and put a 1 in there, it'll update after every run to give you an accurate guess on how long the scrape will take in total.

## To Run
* Make sure output.csv is not currently open (The file can exist but doesnt need to exist as it'll be overwritten)
* Press Run
* Enter Y and press enter
* Results will be outputted to output.csv