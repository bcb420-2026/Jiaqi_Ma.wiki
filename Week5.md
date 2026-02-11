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