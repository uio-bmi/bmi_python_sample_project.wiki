We suggest you have the following structure for all your projects. This setup will make it easy for other people to install your code or develop further on it:

    myProject/
        myProject/
            myPythonFile.py
            someOtherFile.py
            subfolder/
                otherFiles.py
        tests/
            someTest.py

The important part here is that you have two levels of folders: One folder called *myProject* within a parent folder called *myProject* (where you change *myProject* to the name of your project). This way, you can have additional folders (such as *tests*, *docs*, *data* etc) that are not intermingled wit your actual Python code.

You can clone our sample repository in order to start out a new project with this structure:

    git clone ....
    
For more details, check out [this guide](http://python-guide-pt-br.readthedocs.io/en/latest/writing/structure/).
