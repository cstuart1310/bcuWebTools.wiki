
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

***


## To Set Up
Enter a list of URLs into massURLs.txt
One URL per-line, with https:// included

## To Run
* Open your default browser and have a single tab open (Just so URLs don't get skipped while waiting for the browser to open)
* Press Run
* Each page will be opened as a new tab in the browser window