Tools to implement a new "Similar Courses" format across all the course pages.

All scripts give an estimated time, and also use multithreading to ZOOM

***

# similarCourseFinder

Scrapes a given list of URLs, outputs a spreadsheet containing:
* Page Title
* URL
* Faculty
* School
* Number of Similar Courses
* Similar Courses by course name
* Notes (Usually errors)
## Requirements:
* BeautifulSoup - pip install beautifulsoup

## To set up:
* Enter URLs to scrape into links.txt (One link per line, no commas or array stuff needed)

## To run:
* Press run



***

# htmlGenerator
Uses data from a course page (Yes it re-scrapes and that's inefficient but I didn't plan this well) to generate the correct HTML with the right info so it can just be copy-pasted into the CMS.

Checks if a header image from a similar course can be used in the similar tile thingy by checking its' size.

Needs a big file containing media ID's to work (Save CMS Images page html as mediaIds.txt)

***

# Code Spreadsheet
CTRL + A then CTRL + C the content of htmlGenerator's output, then CTRL + A CTRL + V it into the code tab, then (hopefully) the formulas will mean you can just select and copy everything you need for one similarCourse block