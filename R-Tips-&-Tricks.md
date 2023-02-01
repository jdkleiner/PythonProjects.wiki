R installs: 
```r

# check R version
R.Version()

```

```r
.libPaths()

ip = as.data.frame(installed.packages()[,c(1,3:4)])

```

```r

Keyboard Shortcuts: https://support.posit.co/hc/en-us/articles/200711853-Keyboard-Shortcuts-in-the-RStudio-IDE


Ctrl+Shift+A  # Reformat Selection

```

```r
install.packages('pkgname')
```

install package "rhdf5"
```r
if (!require("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install(version = "3.16")

BiocManager::install(c("rhdf5"))
```r