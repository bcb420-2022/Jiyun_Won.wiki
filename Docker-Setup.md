
***
Time estimated: 2 h; taken: 2 h; \
Date started: 2022-01-13; completed: 2022-01-14
***

## Objective:
Install and learn about Docker. \
Learn how to use the bcb420 winter 2022 image to run all assignments for this course. \


## Procedure:

**What is Docker:**
* Container Platform; Docker allows multiple containers (instance of an image) to run on the server. \

**Basic terms:**
* _Container_: an instance of an image; the self-contained running system; multiple containers derived from the same image. 
* _Image_: built from a docker file; an image contains the blueprint of a container. 
* _Volume_: a way to associate data with a container that will persist even after the container. 

**How to Install:**
1. Open Terminal on mac.
2. Navigate to the directory you plan to keep all your code. 
3. Run command: 
`docker run -e PASSWORD=changeit --rm \
-v "$(pwd)":/home/rstudio/projects -p 8787:8787 \
risserlin/bcb420-base-image:winter2022`


## Result:
* Read about what docker is. 
* Successfully installed Docker and completed setting up.
* Issue: Although the Docker installation was successful, the latest version Rstudio did not support the arm64 architecture, so I had to use Rstudio directly from the laptop. 
* Read the page on Rstudio basics. 

## Conclusion:
* Learned about Docker and how it allows users to use Rstudio through docker without installing. 
* Realized Docker is not supported on my laptop so I plan to work on assignments on Rstudio directly from my laptop.

## Reference:
Steipe, B. & Isserlin, R. (2020). Chapter 2 Installing R and RStudio. R - Basics. https://bcb420-2022.github.io/R_basics/r-install.html
