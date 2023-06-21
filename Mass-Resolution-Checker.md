# Course-Scanning Version
Goes through a list of courses and gets the resolution of either the hero image, or gallery images depending on which type of header it detects.

* If the image is the correct res for the type (Hero/Gallery), it'll mark in the spreadsheet as "Ideal".
* If it's +/- 10% of the correct resolution, it'll mark as "Ideal with leeway". You can change this leeway value by adjusting the imgLeeway variable (Needs to be a decimal, eg 10%=1.1, 15%=1.15).
* Any courses with an X or Y resolution outside of the leeway range will be marked as "Needs to be changed".

If you want to change it to look for other image types or the HTML for hero/gallery changes, just swap out the strings in 

`if "<img" in line and "course__image" in line:`

and

* `elif "swiper swiperCourseGallery" in line:`
* `galleryImageSection=site.split("swiper swiperCourseGallery")[1]#after this bit`
* `galleryImageSection=galleryImageSection.split("swiper-button-prev")[0]#before this bit`
to whatever you're looking for

# Non-Course Scanning version
Works almost the same as the above version, but instead checks a URL which directly links to an image instead of linking to a course page

***


## To Set Up
Enter a list of URLs into links.txt (Put links.txt in the same folder as massResolutionChecker.py) One URL per-line, with https:// included

## To Run

* Make sure output.csv is not currently open (The file can exist but doesnt need to exist as it'll be overwritten)
* Press Run
* Enter Y and press enter
* Results will be outputted to output.csv