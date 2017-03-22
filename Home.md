
# Getting started

## I am new to using Github
This section helps you quickly get started using Github.
1) Make sure you have a Github user, if not register one
2) Make sure you are a member of the BMI organization on Github
3) Setup ssh keys with your Github account by following [this guide](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/) 

## I am starting a new Python project
Here are some best practices that will make it easier for other people in the group to run or develop on your code. Follow these steps when you start out a new project and want to host it in the Github organization. 

### 1) Structure your project
We suggest you have the following structure for your project. This setup will make it easy for other people to install your code themselves:

    myProject/
        myProject/
            myPythonFile.py
            someOtherFile.py
            subfolder/
                otherFiles.py
        tests/
            someTest.py

In the beginning, you don't need the test folder. The important part here is that you have two levels of folders: One folder called *myProject* within a parent folder called *myProject* (where you change *myProject* with the name of your project). This way, you can have additional folders (such as *tests*, *docs*, *data*).

### 2) Get your code on Github

1) Go to Github.com and create a new repository. Important: Choose the organization as owner.
2) Since you already have a project locally, we don't need to clone. Just add this new repo as a remote. Go to your project folder in the terminal. Then do:
    
    git init
    git remote add origin git@github.com:organization/**name-of-repo-here**.git

3) Now you are all set. You can commit and push code. Test it by doing:
    
    git commit -am 'Initial commit'
    git push origin master


          
       



