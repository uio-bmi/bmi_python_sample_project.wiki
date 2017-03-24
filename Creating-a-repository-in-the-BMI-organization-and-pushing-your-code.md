
1) Go to Github.com and create a new repository. Important: Choose the organization as owner.
2) Since you already have a project locally, we don't need to clone. Just add this new repo as a remote. Go to your project folder in the terminal. Then do:
    
    `git init` and `git remote add origin git@github.com:organization/**name-of-repo-here**.git`

3) Now you can commit and push your code. Test that it works by doing:
    
    git add **somefile**
    git commit -m 'Initial commit'
    git push origin master
          