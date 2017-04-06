
If you have done this before, and just want to start a new Python project, you can clone this repository (replace YOUR_PROJECT_NAME_HERE in the first line):

    PROJECT_NAME="YOUR_PROJECT_NAME_HERE" # Change this!
    git clone https://github.com/uio-bmi/bmi_python_sample_project.git $PROJECT_NAME
    cd $PROJECT_NAME
    mv -r myproject $PROJECT_NAME

    # Remove this remote, as you probably will add your own later
    git remote remove origin