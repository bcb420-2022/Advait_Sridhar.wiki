## Table of Contents: 
1. [Objective](#-Objective)
2. [Procedure](##-Procedure)
3. Results
4. Conclusion
5. Outlook
6. References

## Objective
Access repo for BCB420, create wiki and course journal, and download docker image

Estimated time: 1 hr

Actual time: 4 hours

Date started: Jan 8, 2022

Date completed: Jan 19, 2022

## Procedure
1. Submitted an issue in bcb420-2022 github student wiki
2. Accepted invite into organization and accessed my repository
3. Created course journal in wiki in my repository
4. Downloaded and installed Docker for Windows
5. Ran following command in Windows PowerShell to access course Dockerfile:

`docker run -e PASSWORD=changeit--rm -v ${PWD}:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2022`

6. Accessed RStudio through docker image at localhost:8787 using username:rstudio and custom password

## Results
I was able to submit an issue and access my repository successfully. It took a few tries to learn how to use Github wikis and create new pages/entries but I was eventually able to figure it out. Successfully started my course journal.

Accessing the course Dockerfile took a lot longer than I expected. I initially used it on my Mac, but Docker desktop and the associated R packages in the container took up too much of my storage space, so I had to switch to a Windows computer which I am not as comfortable with using. It took me a while to figure out how to access a file through PowerShell using the `Set-Location -Path` command. Afterwards the command given on the course overview for installing docker wasn't working for me and I kept getting the following error message: 

-v : The term '-v' is not recognized as the name of a cmdlet, function, script file, or operable program. Check the
spelling of the name, or if a path was included, verify that the path is correct and try again.

I eventually realized it would only work if I put the docker command in one line and then I was successfully able to access the image and container for the course. localhost:8787 worked seamlessly with RStudio and I was successfully able to store .Rmd files locally on my computer.

## Conclusion

Creating my Github repo and wiki was simple and straightforward, but using docker for the first time was a lot more tedious than I thought, mostly due to my inexperience with Windows PowerShell. However, I was still able to get the tasks done successfully and am technically prepared for the rest of the course.

## Outlook
As a non-CS and non-BCB student in this course, it is up to me to make up for the gap in technical skills I may have compared to other students in this class. The difficulties I faced in this initial setup is a sign to increase my preparation for future tasks so that I do not fall behind. This includes thoroughly going through the course manual so that I am more skilled at R and associated skills needed for this course.

## References
Steipe, B. _BCB420 - Computational System Biology_. Chapter 2 - Installing R and RStudio. Retrieved January 19, 2022, from https://bcb420-2022.github.io/R_basics/r-install.html#r_docker

Steipe, B. _BCB420 - Computational System Biology_. Chapter 3 - Your Course Journal. Retrieved January 19, 2022, from https://bcb420-2022.github.io/General_course_prep/journal.html
