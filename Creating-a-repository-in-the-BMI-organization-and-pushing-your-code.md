
1) Go to Github.com and create a new repository. Important: Choose the organization as owner.
2) Since you already have a project locally, we don't need to clone. Just add this new repo as a remote. Go to your project folder in the terminal. Then do:
    
    git init
    git remote add origin git@github.com:organization/**name-of-repo-here**.git

3) Now you are all set. You can commit and push code. Test it by doing:
    
    git commit -am 'Initial commit'
    git push origin master
          