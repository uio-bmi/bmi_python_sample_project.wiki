Best practices

# I am new to using Github
This section helps you quickly get started using Github.
1) Make sure you have a Github user, if not register one
2) Make sure you are a member of the BMI organization on Github
3) Setup ssh keys with your Github account by following [this guide](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/) 

# I am starting a new Python project
Here are some best practices that will make it easier for other people in the group to run or develop on your code.

### Create a separate directory for each project on your machine. 
Your local folder structure could for instance look like this:

    allProjects/
       project1/
       some-other-project/

### Structure inside your project folder
We suggest you have the following structure. This will make it easy for other people to install your code locally and to run tests that might exist:

    myProject/
        myProject/
            myPythonFile.py
            someOtherFile.py
            subfolder/
                otherFiles.py
        tests/

The essential part is that you *don't put all your python files right within the top folder*. Instead, you have another level. This subfolder is typically called the same as the parent folder. At the same level, you have a *test* folder. Another folder that can exist at this level is for instance a *docs* folder.
          
       



