# 1. Objective

1.1 follow and complete [Normalization tutorial](https://bcb420-2026.github.io/Example_Student/normalization/)

# 2. Estimate duration

2 hours

# 3. Progress

3.1 When calling `bookdown::render_book(".")`, error occured when render file `03-visualizing-distributions.Rmd`

```
processing file: 03-visualizing-distributions.Rmd
  |............                                        |  22% [get_data]       

Error in Rscript_render(f, render_args, render_meta, add1, add2) : 
  Failed to compile 03-visualizing-distributions.Rmd
```
I nevigate the the source file and saw a prompt at the top notifying package `tidyverse` is needed but not installed. After instaled, the call `bookdown::render_book(".")` and returned withou error.

3.2 I decide to write practics script in `.rmd` file instead of `.r`. Cuz the experience from writing assignment #1 using `.rmd` makes me agree `.rmd` is better in terms of documentation.

3.3 When loading `tidyverse` package, there are a lot of conflict function, functions of same name from different packages, I'm not sure should I fix it now or ignore them. I will just ignore them cuz I'm lazy

```
> library(tidyverse)
── Attaching core tidyverse packages ──────────────────────────────────────────────── tidyverse 2.0.0 ──
✔ forcats   1.0.1     ✔ purrr     1.2.0
✔ lubridate 1.9.5     ✔ tidyr     1.3.2
── Conflicts ────────────────────────────────────────────────────────────────── tidyverse_conflicts() ──
✖ data.table::between()    masks dplyr::between()
✖ Biobase::combine()       masks BiocGenerics::combine(), dplyr::combine()
✖ tidyr::expand()          masks Matrix::expand()
✖ tidyr::extract()         masks R.utils::extract()
✖ dplyr::filter()          masks stats::filter()
✖ data.table::first()      masks dplyr::first()
✖ lubridate::hour()        masks data.table::hour()
✖ lubridate::isoweek()     masks data.table::isoweek()
✖ lubridate::isoyear()     masks data.table::isoyear()
✖ dplyr::lag()             masks stats::lag()
✖ data.table::last()       masks dplyr::last()
✖ lubridate::mday()        masks data.table::mday()
✖ lubridate::minute()      masks data.table::minute()
✖ lubridate::month()       masks data.table::month()
✖ tidyr::pack()            masks Matrix::pack()
✖ BiocGenerics::Position() masks ggplot2::Position(), base::Position()
✖ lubridate::quarter()     masks data.table::quarter()
✖ lubridate::second()      masks data.table::second()
✖ biomaRt::select()        masks dplyr::select()
✖ purrr::transpose()       masks data.table::transpose()
✖ tidyr::unpack()          masks Matrix::unpack()
✖ lubridate::wday()        masks data.table::wday()
✖ lubridate::week()        masks data.table::week()
✖ lubridate::yday()        masks data.table::yday()
✖ lubridate::year()        masks data.table::year()
ℹ Use the conflicted package to force all conflicts to become errors
```

3.4 Since I'm writing my script in a different directory from the tutorial book, thus the `source("./supp_functions.R")` won't work. So I manually move [supp_functions.R](https://github.com/bcb420-2026/Example_Student/blob/main/in_class_exercises/normalization/supp_functions.R) into the directory where scritp reside.

3.5 change 
```
dge <- DGEList(counts = counts)
```
to
```
dge <- DGEList(counts = x)
```

# 4. Link to work script
[here](https://github.com/bcb420-2026/Jiaqi_Ma/tree/main/Week5)