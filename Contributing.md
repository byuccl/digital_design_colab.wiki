## Setup
The first step to contributing is to make a branch. This is the best way to test your changes before committing them to the repository. To make a branch, go to the main page of this repository and click branches from the options at the top. Then click new branch in the top right corner and give it a name. When you clone the repository, you can use `git checkout branch-name` to edit your branch. [Here](https://github.com/Kunena/Kunena-Forum/wiki/Create-a-new-branch-with-git-and-manage-branches) is a list of of some helpful git commands to manage branches.

## Making Changes
We've found that the easiest way to edit files is to open the repository in VS Code. VS Code will render the `.ipynb` files pretty well. However, it is worth noting that when they are loaded into Google Colabs some of the formatting will change. For example, VS code doesn't render the titles that can be used to hide code blocks. In order to test the functionality of your changes, push them to your branch. Then open the notebook by clicking the link from the repository. In the URL, change the word master to your branch name. For example, `github/byuccl/digital_design_colab/blob/master/Exercises/boolean_algebra/boolean_algebra.ipynb` should become `github/byuccl/digital_design_colab/blob/branch-name/Exercises/boolean_algebra/boolean_algebra.ipynb`. You will also need to make this change in the URL used by the `import_text` function in the setup block. This will run the notebook from your branch instead of from master.

## How Notebooks Work

### Structure
There are 3 types of notebooks: Exercises, Labs, and Tutorials. Each of these has a directoty in this repository, and within each directory there is a directory for each notebook. Each notebook has a `.ipynb` file that is run on Google Colab, and directories for associated files and media. We import these files at the start of each notebook so the data can be used to create questions for the user. 

### Learning Exercises
Learning exercise notebooks will use multiple choice questions, free response questions, or truth tables. Multiple choice and free response questions have a template in the Templates directory of this repository. A learning exercise notebook will import this template, along with file from its own directory with specific questions and answers for the topic of the notebook. The template contains all of the code needed to create the questions, and the notebook specific file contains a python dictionary that will be loaded in the setup block of the notebook. The line `create_frq_dictionary(get_data())` passes the dictionary to the template and the questions will be able to run after that by calling `print_frq_grid(question_number)`. Truth tables to not use a template, they just a file in the notebooks directory with all of the questions and functional code in one file. This is because truth tables are not used in many notebooks so there is a smaller need to generalize the functionality.

### Labs



### Tutorials
Most of the tutorial notebooks are just markdown text that explain how to run the notebooks. The XDC file tutorial functions similarly to the lab but does not use the simulation workspace to write code. The simulation workspace tutorial is also similar to the labs but does not use the F4PGA tool-chain to prepare a design to run on hardware. The bash file system tutorial uses a question system similar to the learning exercise notebooks. 