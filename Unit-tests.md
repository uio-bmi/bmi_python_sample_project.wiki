# Our quick suggested setup for unit testing
1) Create a folder in your project called `tests`. 
2) Within that folder, create one or more files starting with test, e.g. `testSequencing.py`.

Each file uses pythons `unittest` module and follows [this setup](https://github.com/uio-bmi/bmi_python_sample_project/blob/master/tests/sample_test.py).

3) Run the tests in a single file by just running that file: `python3 tests/testSequencing.py`.
4) Install nosetest (`pip install nose`) to very easily run all your tests by just running `nosetests` within your tests directory

# Details