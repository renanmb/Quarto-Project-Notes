# Quarto Debugging Issues


How to solve Path misconfiguration issues, the quarto project indepent of its location is trying to load the same renv project.

```bash
~/Documents/GitHub/renanmb/CAP-6771---Data-Mining/module-8$ quarto preview final-project-report.qmd

Error: failed to create directory at path '/website/renv/library/linux-ubuntu-jammy/R-4.5/x86_64-pc-linux-gnu'
Traceback (most recent calls last):
7: renv::load(project = "/website")
6: renv_load_libpaths(project)
5: renv_init_libpaths(project)
4: lapply(libpaths, ensure_directory)
3: FUN(X[[i]], ...)
2: stopf("failed to create directory at path '%s'", path)
1: stop(sprintf(fmt, ...), call. = call.)
Execution halted
Error: failed to create directory at path '/website/renv/library/linux-ubuntu-jammy/R-4.5/x86_64-pc-linux-gnu'
Execution halted
Problem with running R found at /usr/local/bin/Rscript to check environment configurations.
Please check your installation of R.

WARN: Error encountered when rendering files
```

## Step 1 — Find the rogue global config

The .Rprofile can only exist a couple of locations so lets find what is causing the issue in the system.

```bash
find -name .Rprofile

# Output
./.Rprofile
find: ‘./Documents/Kit/shared/screenshots’: Permission denied
./Documents/GitHub/renanmb/STA-6856---Time-Series-Analysis---Fall-2025/.Rprofile
./Documents/GitHub/renanmb/IDC-6940---Capstone-Project-Fall-2025/website/.Rprofile
./Documents/GitHub/renanmb/IDC-6940---Capstone-Project-Fall-2025/website/website/.Rprofile
./Documents/GitHub/renanmb/CAP-6771---Data-Mining-Project/website/.Rprofile
./Documents/GitHub/renanmb/CAP-6771---Data-Mining/.Rprofile
```


For a complete witch hunt of the rogue global config run the following commands.

```bash
echo "---- R env vars ----"
env | grep RENV

echo "---- user Rprofile ----"
cat ~/.Rprofile 2>/dev/null

echo "---- user Renviron ----"
cat ~/.Renviron 2>/dev/null

echo "---- system Rprofile ----"
sudo cat /usr/lib/R/etc/Rprofile.site 2>/dev/null

echo "---- system Renviron ----"
sudo cat /usr/lib/R/etc/Renviron.site 2>/dev/null
```


```bash
(base) goat@goat-MS-7E48:~$ echo "---- R env vars ----"
env | grep RENV

echo "---- user Rprofile ----"
cat ~/.Rprofile 2>/dev/null

echo "---- user Renviron ----"
cat ~/.Renviron 2>/dev/null

echo "---- system Rprofile ----"
sudo cat /usr/lib/R/etc/Rprofile.site 2>/dev/null

echo "---- system Renviron ----"
sudo cat /usr/lib/R/etc/Renviron.site 2>/dev/null

# OUTPUTS

---- R env vars ----
---- user Rprofile ----
Sys.setenv(RENV_PATHS_CACHE = '/website/renv/cache')
renv::load(project = '/website')
---- user Renviron ----
---- system Rprofile ----

##						Emacs please make this -*- R -*-
## empty Rprofile.site for R on Debian
##
## Copyright (C) 2008 - 2018  Dirk Eddelbuettel and GPL'ed
##
## see help(Startup) for documentation on ~/.Rprofile and Rprofile.site

# ## Example of .Rprofile
# options(width=65, digits=5)
# options(show.signif.stars=FALSE)
# setHook(packageEvent("grDevices", "onLoad"),
#         function(...) grDevices::ps.options(horizontal=FALSE))
# set.seed(1234)
# .First <- function() cat("\n   Welcome to R!\n\n")
# .Last <- function()  cat("\n   Goodbye!\n\n")

# ## Example of Rprofile.site
# local({
#  # add MASS to the default packages, set a CRAN mirror
#  old <- getOption("defaultPackages"); r <- getOption("repos")
#  r["CRAN"] <- "http://my.local.cran"
#  options(defaultPackages = c(old, "MASS"), repos = r)
#})

## We set the cloud mirror, which is 'network-close' to everybody, as default
local({
    r <- getOption("repos")
    r["CRAN"] <- "https://cloud.r-project.org"
    options(repos = r)
})
---- system Renviron ----
##						Emacs please make this -*- R -*-
## empty Renviron.site for R on Debian
##
## Copyright (C) 2008 - 2022  Dirk Eddelbuettel and GPL'ed
##
## see help(Startup) for documentation on ~/.Renviron and Renviron.site

# ## Example ~/.Renviron on Unix
# R_LIBS=~/R/library
# PAGER=/usr/local/bin/less

# ## Example .Renviron on Windows
# R_LIBS=C:/R/library
# MY_TCLTK="c:/Program Files/Tcl/bin"

# ## Example of setting R_DEFAULT_PACKAGES (from R CMD check)
# R_DEFAULT_PACKAGES='utils,grDevices,graphics,stats'
# # this loads the packages in the order given, so they appear on
# # the search path in reverse order.

## # We comment out this line in the default Renviron, you can re-enable it here
## # @R_PLATFORM@ can be eg x86_64-pc-linux-gnu, see /etc/R/Renviron for R_PLATFORM
## # @MAJ_MIN_VERSION@ is likely something like '3.4', see /etc/R/Renviron too
## #
## # Also note that you set this per-user via '%p' and '%v' for platform and version
#R_LIBS_USER=${R_LIBS_USER-'~/R/@R_PLATFORM@-library/@MAJ_MIN_VERSION@'}

## edd May 2019
##
## Debian (and its derivatives) impose a set of compiler flags to prevent some known
## security issues with compiled code.  These flags then become defaults for R as well
## (see eg /etc/R/Makeconf) but nevertheless confuse R as warnings get triggers.  Users,
## on the other hand, are often stumped about these.  So with this variable we declare
## these options as known for the local checks on the machine this file is on.
##
## See Section 8 of the R Internals manual for many more options to customize tests.
_R_CHECK_COMPILATION_FLAGS_KNOWN_='-Wformat -Werror=format-security -Wdate-time'

## edd Apr 2003  Allow local install in /usr/local, also add a directory for
##               Debian packaged CRAN packages, and finally the default dir
## edd Jul 2007  Now use R_LIBS_SITE, not R_LIBS
## edd Mar 2022  Now in Renviron.site reflecting R_LIBS_SITE
R_LIBS_SITE="/usr/local/lib/R/site-library/:${R_LIBS_SITE}:/usr/lib/R/library"
```

## Step 2 — Remove the global renv activation

The desired behavior is that you want **renv** to activate per-project only, never globally. Therefore delete any line referencing **/website** or **renv** from:

**User files**

```bash
~/.Rprofile
~/.Renviron
```

**System files (rare but possible)**

```bash
/usr/lib/R/etc/Rprofile.site
/usr/lib/R/etc/Renviron.site
```

In this particular case the file ```~/.Rprofile``` should either be empty or deleted.

Delete the trouble maker

```bash
rm ~/.Rprofile
```


## Step 3 — Fix the broken renv hook cache

At this point the R sessions already cached the bad config, so we must clean R caches renv activation. 

Clean it running these commands:

```bash
sudo rm -rf ~/.cache/R/renv
sudo rm -rf ~/.local/share/renv
```

## Step 4 — Verify R no longer auto-loads /website

You should NOT see anything about renv loading.

```bash
R -q -e "sessionInfo()"
```

Output Example:

```bash
> sessionInfo()
R version 4.5.1 (2025-06-13)
Platform: x86_64-pc-linux-gnu
Running under: Ubuntu 22.04.5 LTS

Matrix products: default
BLAS:   /usr/lib/x86_64-linux-gnu/openblas-pthread/libblas.so.3 
LAPACK: /usr/lib/x86_64-linux-gnu/openblas-pthread/libopenblasp-r0.3.20.so;  LAPACK version 3.10.0

locale:
 [1] LC_CTYPE=en_US.UTF-8       LC_NUMERIC=C              
 [3] LC_TIME=en_US.UTF-8        LC_COLLATE=en_US.UTF-8    
 [5] LC_MONETARY=en_US.UTF-8    LC_MESSAGES=en_US.UTF-8   
 [7] LC_PAPER=en_US.UTF-8       LC_NAME=C                 
 [9] LC_ADDRESS=C               LC_TELEPHONE=C            
[11] LC_MEASUREMENT=en_US.UTF-8 LC_IDENTIFICATION=C       

time zone: America/Indiana/Tell_City
tzcode source: system (glibc)

attached base packages:
[1] stats     graphics  grDevices utils     datasets  methods   base     

loaded via a namespace (and not attached):
[1] compiler_4.5.1
> 
```


## Step 5 — Reinitialize renv properly in your project

Now go to your Quarto project and run ```R```:

```bash
R
```

Then inside R, initialise the RENV

```r
renv::init()
renv::snapshot()
q()
```

This will create the following structure and pay attention the .Rprofile is project-scoped, not global.

```pgsql
project/
 ├─ renv/
 ├─ renv.lock
 └─ .Rprofile   ← project-local activation (correct)
```

## RENV shared library

Instead of a Globa Rprofile you actually wanted a shared library

This shares compiled packages without sharing environments.

```r
renv::settings$use.cache(TRUE)
```

## TLDR

Never ever make a Global .Rprofile

```txt
Sys.setenv(RENV_PATHS_CACHE = '/website/renv/cache')
renv::load(project = '/website')
```

