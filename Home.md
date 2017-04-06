# About

This wiki aims to give a short description of best practices and standards that we try to follow when developing  Python projects in the BMI group. Guides for other types of projects (e.g. R) will be created later. Choose one of the three subguides, depending on your needs/experience:

1) [[I am new to git, and want to host my Python project here|New to git]] 
2) [[I have some experience with git and Python, and want to host my Python project here|Best practices for Python projects]]
3) [[I am experienced with Python and git, and just want to get a quick overview of the practices used here|Summary of standards and best practices]]

# Create a new Python project by cloning this repo
If you have done this before, and just want to start a new Python project, you can clone this repository (replace YOUR_PROJECT_NAME_HERE):

    PROJECT_NAME="YOUR_PROJECT_NAME_HERE"
    git clone https://github.com/uio-bmi/bmi_python_sample_project.git YOUR_PROJECT_NAME
    cd PROJECT_NAME
    mv -r myproject PROJECT_NAME

    # Remove this remote, as you probably will add your own later
    git remote remove origin
    

       
# Overview of guides in this wiki
- [Using ssh-keys with Github](https://help.github.com/articles/connecting-to-github-with-ssh/)
- [[Very basic guide on how to create a github repository in the *uio-bmi*|Creating a repository in the BMI organization and pushing your code]]
- [[Using Sphinx to create documentation for your project|Documenting your Python project]]
- [[Structuring your Python project|Structuring your Python project]]
- [[Dealing with Python dependencies|Handling Python dependencies]]
- [[Writing unit tests|Unit tests]]
- [[Setting up Pycharm to work with git|Setting up Pycharm to work with git]]
- [[Useful Pycharm tricks and tips|Useful Pycharm tricks and tips]]


