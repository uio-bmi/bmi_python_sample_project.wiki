If your code depends on other Python packages, it is a very good idea to specify the dependencies in a requirements.txt file. Then, other people that want to run your code, and need the dependencies, can easily install all dependencies by just running `pip install requirements.txt`.

See [this guide](https://pip.readthedocs.io/en/1.1/requirements.html) for more details on how to create you requirments.txt file. The following outlines a way to automatically create this file.

# Using virtualenv
This is a very quick introduction to virtual environments, meant to give you the basic you need to benefit from this very powerful way of working. A more detailed tutorial can be [found here](https://realpython.com/blog/python/python-virtual-environments-a-primer/) or by just doing a search on Google.

## What are virtual environments?
A virtual environment is an isolated environment where Python and specific Python packages live isolated from the rest of your system. That means you can have a separate virtual environment for a specific project, making it easy to keep all dependencies for a project separated from the rest of your general Python environment.

## Why use virtual environments?
- Makes it almost guaranteed that someone else can install and run your code, as long as they build the same virtuale environment
- Makes it very easy to "store" all the dependencies of a project, without needing to keep track of them manualy
- You avoid the problem where you have different Python projects that require different versions of a dependency
 

## Very quick guide to get you started

1) Install virtualenv: `pip install virtualenv`
2) Create a virtual environment for your project. This command will create a folder that is your virtual environment. You can run it inside your project directory, but make sure you do not add the the virtual environment folder to you git repository: `virtualenv YOUR_NAME_OF_THE_ENVIRONMENT`
3) Activate the virtual environment. Run `source YOUR_NAME_OF_THE_ENVIRONMENT/bin/activate`

The terminal you are in should show the name of the virtualenvironment to the left, indicating that this environment is now *active*. This means that whenever you do `pip install somepackage`, that package will be installed only to that virtual environment. To leave the virtual environment, run `deactivate`.

The big benefit is that now you can do `pip freeze > requirements.txt`, and requirements.txt will contain all the packages in the environment. Make sure that requirements.txt is added to your repository. When you or someone else want to run your code on a new computer, all they need to to is `pip install requirement.txt' (preferably within a virtual environment again), leaving them with the exact same setup that you had when you developed the code.


  