
***
Time estimated: 3 h; taken: 4 h; \
Date started: 2022-01-18; completed: 2022-01-25
***

## Objective:
Review on R basics. 


## Procedure/Result:

### **[Chapter 2: _Installing R and RStudio_]**
- **Metasyntactic variables**
    - Use angle brackets “<>” to indicate that you are not writing the literal variable, but substitute the correct value (without <>) .
        - ex) <your name>, you type **Jiyun Won**
        - ex) <Year>, you type **2022**
    - “>” character at the beginning of the line is R’s input prompt that tells you that you can type something now.
        - ex) **>** getwd()
    - “#” character marks the text as a comment which is not executed by R.
- **The environment**
    - You can use R and RStudio through docker without installing.
- **Docker**
    - Changing versions and environment are a continuing struggle with bioinfo pipelines and computational pipelines. An analysis performed a year ago might not run today.
    - so, one of the best solutions to reproducibility issues is containing your pipeline or workflow in its own coding environment, where everything from the operating system, programs and packages are defined and can be built from a set of given instructions.
    - **We will be using the [bcb420-base-image:winter2022](https://hub.docker.com/repository/docker/risserlin/bcb420-base-image) docker image to run all or your submitted notebooks.**
- **What is Docker**
    - Docker is a container platform
    - We can run multiple **containers** on our docker server.
        - A **container** is an instance of an image.
        - The image is built based on a set of instructions but consists of an operating system, installed programs and packages.
        - Often images are built off of previous images with specific additions you need for your pipeline
- **Docker - Basic term definition**
    - Container:
        - An instance of an image.
        - The self-contained running system
        - multiple containers derived from the same image
    - Image:
        - An image contains the blueprint of a container
        - Image built from a docker file
    - Docker volumes:
        - Anything written on a container will be erased when the container is erased BUT anything written on a filesystem that is separate from the container will persist even after a container is turned off.
        - A volume is a way to associate data with a container that will persist even after the container.
        - docker run command (that creates our container):
            - `-v ${PWD}:/home/rstudio/projects`
- **Install Docker**
    - Open Terminal
    - Navigate to directory where you plan on keeping all your code.
    - Run commmand:
`        `
        `docker run -e PASSWORD=changeit --rm \`
        
        `-v "$(pwd)":/home/rstudio/projects -p 8787:8787 \`
        `risserlin/bcb420-base-image:winter2022`

### **[Chapter 3: _Setting up R_]**
- **Git**
    - Open RStudio → File → NewProject → Version Control → Git → enter repository URL → Browse... to find course folder → Open → Create Project 0> type init() into the console pane
- **Working Directory**
    - Execute “getwd()” to list current working directory
    - Use the “setwd(*argument*)” to set directory
        - “ ~ ” : for the home directory
        - “ . ” : for the current directory
        - “ .. “: for the parent directory
- **.Rprofile: startup command**
    - instead of typing “setwd()” command, execute .Rprofile script
- **The “workspace”**

### **[Chapter 4: _R Console, Notebooks, and Scripts_]**
- RNotebooks
    - Rnotebooks are a mixture of markdown and code.
- User Interface
    - Both R and RStudio have a GUI
    - GUIs are useful when you are not sure what you want to do.

### **[Chapter 5: _R Help_]**
- R help
    - help() function
        - Shorthand: “?”
            - ex) **help**(rnorm) → **?**rnorm

### **[Chapter 6: _Basic R Syntax_]**
- **%%** : Modulo operation (remainder of integer division)
- **%/%** : Integer Division
- **! TRUE** : not true
- **&** : AND
- **|** : OR
- **tail(”list”, n)** : return the last n rows/elements

### **[Chapter 7: _R Scalars and Vectors_]**
- Scalar Data
    - Scalar are single numbers, the “atomic” parts of more complex datatypes.
    - ex) **x ← 3.14**
    - **length(x) = 1** (length of 1 element in vector)
    - **x[1] —> 3.14** (its first element is 3.14)
    - **x[2] —> NA** (does not exist)
- Scalar types
    - The Scalar types supported:
        - **Boolean**: TRUE or FALSE
        - **Integers/floats/complex numbers:** Numeric
        - **Strings:** character
    - **mode(””)**: returns the mode of an object
    - **typeof(””)**: returns its type
    - **class(””)**: returns the class it belongs to
- as.____ operators
    - **as.integer(3.0)**: return 3 - integer value
    - **as.numeric(”4”):** return 4 - character to numeric
    - **as.logical( c(2, 3, 0, F, 1.2, T, NA ))**
        - TRUE, TRUE, FALSE, FALSE, TRUE, TRUE, FALSE
    - **as.character(3)**: return “3” - integer to character
- range operator
    - **num example:**
        - a ← 7
        - b ← 6:7
        - str(b) which is → int [1:2] 6 7
        - **a == b[2]**
            - TRUE
        - **identical(b[2], a)**
            - FALSE
- generating sequences
    - **seq(from=2, to=6, by=2) :** int between 2-6 increasing by 2
        - '[1] 2 4 6'
- Negative indices
    - **(a ← -(1:4) )** : negative indices
        -  '[1] -1 -2 -3 -4'
- Subsetting by Boolean vectors
    - myVec <- c(1, 1, 3, 5, 8, 13, 21, 34, 55, 89)
    - myVec > 4
        - `[1] FALSE FALSE FALSE TRUE TRUE TRUE TRUE TRUE TRUE TRUE`
    - myVec[myVec > 4];
        - `[1] 5 8 13 21 34 55 89`
- Matrices and higher-dimensional objects
    - ( a ← 1:12 )
        - `[1] 1 2 3 4 5 6 7 8 9 10 11 12`
    - dim(a) <- c(2,6)
        - a
    
    ```
    ##      [,1] [,2] [,3] [,4] [,5] [,6]
    ## [1,]    1    3    5    7    9   11
    ## [2,]    2    4    6    8   10   12
    ```
    
    - dim(a) <- c(2,2,3)
        - a
    
    ```
    ## , , 1
    ##
    ##      [,1] [,2]
    ## [1,]    1    3
    ## [2,]    2    4
    ##
    ## , , 2
    ##
    ##      [,1] [,2]
    ## [1,]    5    7
    ## [2,]    6    8
    ##
    ## , , 3
    ##
    ##      [,1] [,2]
    ## [1,]    9   11
    ## [2,]   10   12
    ```
    
    - **dim(a)** **:** returns the dimensions of “a” in a vector
    - **dim(a)[3]:** only the size of the third dimension of “a”
    - **nrow() :** returns the # of rows
    - **ncol() :** returns the # of columns
    - rbind() : bind by row
        - ( m1 <- rbind(a, b) )
        
        ```
        ##   [,1] [,2] [,3] [,4]
        ## a    1    2    3    4
        ## b    5    6    7    8
        ```
        
        - ( m2 <- cbind(a, b) )
        
        ```
        ##      a b
        ## [1,] 1 5
        ## [2,] 2 6
        ## [3,] 3 7
        ## [4,] 4 8
        ```
        
    - **Extracting rows or columns from a matrix**
        - m[1,] # first row
        - m[, 2] # second column
        - m[3, 2] # element at row == 3, column == 2
        - m[3:4, 1:2] # submatrix: rows 3 to 4 and columns 1 to 2

### **[Chapter 10: _Subsetting and Filtering R Objects_]**
- **order()**: to return values that are sorted
- ( x <- sample(1:10) )
    - `## [1] 1 3 9 7 5 8 2 10 4 6`
- x[4] <- 99
    - x
    
    - `## [1] 1 3 9 99 5 8 2 10 4 6`
    
- ( x <- x[**order(x)**] )
    - `## [1] 1 2 3 4 5 6 8 9 10 99`

### **[Chapter 11: _Control Structures in R_]**
- in-built functions:
    - **all** - are all values in the set TRUE
    - **any** - are any of the values in the set TRUE
    - **exists** - does the object exist
    - **is.character** - is the object of type character
    - **is.factor** - is the object of type factor
    - **is.integer** - is the object of type integer
    - **is.null** - is the object null
    - **is.na** - is the object NA
    - **is.nan** - is the object infinite.
    - **is.numeric** - is the object of type numeric
    - **is.unsorted** - is the object sorted
    - **is.vector** - is the object of type vector
- if and else:
    
    ```
    if (<conditional expression evaluates to TRUE>) {
        <execute this block>
    }elseif (<expression evaluates to TRUE>) {
        <execute this block>
    }else {
        <execute this block>
    }
    ```
    
- OR and AND:
    - **OR :** | and ||
    - **AND :**  & and &&
    - **what about && and ||?**
        
        ex) `x > 3 && x < 17   *# FALSE:*`
        
        ex) **`if** (**length**(x) == 0 || **is.na**(x)){`
        
          `**print**("zero")` 
        
           `}`
        
        - Chained "OR" expressions can be aborted after the first **TRUE** is encountered
        - Chained "AND" expressions can be aborted after the first **FALSE**.
- ifelse:
    - ifelse(5 > 7, TRUE, FALSE)
    
    ex) **ifelse(runif(1) > 0.5, "pickles", "cucumbers")**
    
    `## [1] "pickles"`
    
- for:
    
    ```
    for (iin 1:10) {
    print(c(i, i^2, i^3))
    }
    ```
    
- seq_along() vs. Range:
    - Seq. from e to pi
        - ( v5 <- seq(exp(1), pi, length.out = 5) )
        
        `## [1] 2.718282 2.824110 2.929937 3.035765 3.141593`
        
        - `seq_along(v5)`
            - Builds a vector of indices
                
                `## [1] 1 2 3 4 5`
                
        
        ```
        **for (iinseq_along(v5))** {
        print(v5[i])
        }
        ```

### **[Chapter 12: _R Functions_]**
Complex() function: 

- complex(1)     # length of 1 vector
    
    `## [1] 0+0i`
    
- complex(4)    # 4 vectors
    
    `## [1] 0+0i 0+0i 0+0i 0+0i`
    
- complex(1, 2)    # 1 vector , real number 2
    
    `## [1] 2+3i`
    
- complex (1, 2, 3)  # 1 vector, real = 2, imaginary=3
    
    `## [1] 2+3i`
    
- complex (4, 2, 3)  # 4vectors, real= 2, imaginary=3
    
    `## [1] 2+3i 2+3i 2+3i 2+3i`

### **[Chapter 13: _R Plots_]**
- Generic plots:
    - plot()
    - pie()
    - hist()
    - stripchart()
    - stem()
    - barplot()
    - boxplot()



## Reference:
Steipe, B. & Isserlin, R. (2020). R - Basics. https://bcb420-2022.github.io/R_basics/
