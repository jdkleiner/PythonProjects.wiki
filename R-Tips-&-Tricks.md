R installs: 
```r

# check R version
R.Version()

```

```r
.libPaths()

ip = as.data.frame(installed.packages()[,c(1,3:4)])

```


Keyboard Shortcuts: https://support.posit.co/hc/en-us/articles/200711853-Keyboard-Shortcuts-in-the-RStudio-IDE
```r

Ctrl+Shift+A  # Reformat Selection

```

```r
install.packages('pkgname')
```

On Ubuntu
```r
R # to enter the R environment
q() # to quit
cd /var/www/R
```


install package "rhdf5"
```r
if (!require("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install(version = "3.16")

BiocManager::install(c("rhdf5"))
```


R Markdown 
- https://rmarkdown.rstudio.com/articles_docx.html

Mac
- Updated Keyboard Shortcut for "Run Current Line or Selection" from Cmd+Enter to Cmd+R
- For running Rmd: 
   - Tried installing TinyTeX in R: `tinytex::install_tinytex()`
   - still need admin auth for this method