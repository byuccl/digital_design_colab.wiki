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
Lab notebooks have to create a workspace to write code in, simulate the design, and eventually run it through synthesis and place and route to generate a bitstream. Each lab has a directory in the Labs folder where all of the associated files and media can be found. At the beginning of each lab, these files are imported along with some files from the Labs/bin directory. Additionally, some software is install on the virtual machine hosting the notebook in the setup block of each lab (Verilator, VCD, and Wavedrom). Verilator is used to simulate designs that are written, and VCD and Wavedrom are waveform viewers to display the results of the simulation. 

From the Labs/bin directory there are several important files. `simulation.py` is responsible for creating the simulation workspace that user can write code in. `vcd2wd.py` converts the output of the simulation to a format that can be displayed by Wavedrom. `TBtemplate.py`, `simTemplate.txt`, and `simTemplate2.txt` are all necessary for running test benches. `errorFeedback.py` attempts to make the output of the F4PGA toolchain easier to understand. From the lab specific file directory, there are several more important files. `import_all.py` is imported first, and then it as a functions to import all of the other necessary files from both the bin and the files directories. The other files that are imported are design files for users to write to. Each module has a `.sv` for writing SystemVerilog and a `.stm` file for writing simulation instructions. There will also be `.cpp` testbenches for some modules. 

The final section of each lab is installing and running the F4PGA toolchain. F4PGA is an open source toolchain for synthesis, place and route, and bitstream generation from Verilog code. Along with a SystemVerilog source file, an XDC file and a Makefile are required to use the toolchain. Both of these files are generated in a code block rather than being imported from this repository. Both installing and running the toolchain take a long time to complete in Google Colab.


### Tutorials
Most of the tutorial notebooks are just markdown text that explain how to run the notebooks. The XDC file tutorial functions similarly to the lab but does not use the simulation workspace to write code. The simulation workspace tutorial is also similar to the labs but does not use the F4PGA tool-chain to prepare a design to run on hardware. The bash file system tutorial uses a question system similar to the learning exercise notebooks. 

### Questions
If there are any questions or concerns about contributing to the notebooks or how parts of it work, please email Zachary Driskill zd227@byu.edu or Weston Smith wms29@byu.edu

## How To create a lesson

### creating frq file

create a .frq python file. Write a frquestions dictionary with the keys as the questions, and each key is a list of 3 [the question, the answer, the question's number]. Also create a get_data function that will return this dictionary. An example is provided below:

```python
The dictionary that holds the questions and the answers.
Answers can be String or Int type. This does change the function used to create the grid object as shown
The key is Q + Question Index. 
"""
frquestions = {
    "Q1": ["What is `1001` + `0110` in Binary? (Its unsigned)", 1111, "Question 1"],
    "Q2": ["What is `0111` + `0011` in Binary? (Its unsigned)", 1010, "Question 2"],
    "Q3": [
        "What is `1010101`+0101101` in Binary? (Its unsigned)",
        10000010,
        "Question 3",
    ],
    "Q4": [
        "What is the value of `1111` + `0100`? (Put 9999 for overflow)",
        9999,
        "Question 4",
    ],
    "Q5": [
        "What is the value of `1010` + `0111`? (Put 9999 for overflow)",
        9999,
        "Question 5",
    ],
    "Q6": ["What is `1001` + `0110` in Binary? (2's complement)", 1111, "Question 6"],
    "Q7": ["What is `0111` + `0011` in Binary? (2's complement)", 1010, "Question 7"],
    "Q8": [
        "What is `1010101`+0101010` in Binary? (2's complement)",
        1111111,
        "Question 8",
    ],
    "Q9": ["What is `1100` - `1001` in Binary? (2's complement)", 11, "Question 9"],
    "Q10": ["What is `0111` - `0011` in Binary? (2's complement)", 100, "Question 10"],
}

def get_data():
    return frquestions
```
### creating the collab
Go to this link and do the following: [create_lesson](https://colab.research.google.com/drive/1-xXACuJu-tBaSNXSyMjTQTLGBVAZnT_K?usp=sharing)
- Upload the frq file into the collab.
- edit the cells, add necessary text, and import the correct files to make your lesson. 
- save the collab and after review, commit the changes into the repo. 