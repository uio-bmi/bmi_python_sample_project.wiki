We suggest you have the following structure for all your projects. This setup will make it easy for other people to install your code or develop further on it:

    myProject/
        myProject/
            myPythonFile.py
            someOtherFile.py
            subfolder/
                otherFiles.py
        tests/
            someTest.py

In the beginning, you don't need the test folder. The important part here is that you have two levels of folders: One folder called *myProject* within a parent folder called *myProject* (where you change *myProject* with the name of your project). This way, you can have additional folders (such as *tests*, *docs*, *data*).
