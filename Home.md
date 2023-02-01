Welcome to the templates wiki!

# Instructions

After you make changes to the package:

* Save.
* Update documentation.`devtools::document()`
* Run build checks. `devtools::check()`
* Build package. `devtools::build()`

[See R Notes on packages](https://brad-cannell.github.io/r_notes/my-package-notes.html)

# RMD Templates

Notes on adding Rmd templates to the package.

[R Notes on creating R Markdown templates](https://brad-cannell.github.io/r_notes/creating-rmd-templates.html)

# QMD Templates

Notes on adding qmd templates to the package. 

* As of this writing, there isn't a way to add a qmd template to RStudio's `New Quarto Document` dialogue box the way you can with Rmd documents.
* Following the advice on this [blog post](https://spencerschien.info/post/r_for_nonprofits/quarto_template/), I was able to create a qmd template file. 
* The catch is you also have to write a function to load the template file. For example, to load the "No Output" template file, I have to submit `templates::new_quarto_no_output()` to the console.
* I was also able to create an addin for the function using [these instructions](https://rstudio.github.io/rstudioaddins/#:~:text=If%20you%20want%20to%20create,at%20inst%2Frstudio%2Faddins.)