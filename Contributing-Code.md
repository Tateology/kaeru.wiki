# First steps

Create a fork of the project on GitHub. Clone your fork on your computer to work on it, and configure this local copy to be able to sync with the master Kaeru repository, so you can merge in any updates that happen to the codebase while you are working on your stuff (see https://help.github.com/articles/configuring-a-remote-for-a-fork/).

# Requirements for contributing code
Your code must be compatible with the current version on the master Kaeru repository and extend it with some working functionality. You should be confident that your code works and did not break anything else, and you must provide a reasonable amount of tests add some evidence for that (also, run all the existing tests for other parts of the project to make sure nothing else broke). We are using the [django testing framework](https://docs.djangoproject.com/en/1.7/topics/testing/overview/).

Finally, your code should be well-documented, i.e. every class should have a comment above its definition stating the purpose and general workings of the class, and every function or method should be commented, where the comments have two parts: a general description of the function, in particular how its inputs and outputs are related and what state might be manipulated (e.g. when some file is changed or something is changed in the database), and a signature, that is, a line that states the input and output types. For example, here is a hypothetical comment for an add_user method:

    # Takes a username and a password (both must be non-empty), creates a user with
    # those credentials in the database and returns the new user's ID
    # String,String -> Integer
    def add_user(name,pwd) :
        ...

# Creating pull requests
Once your codebase meets the requirements above, create a pull request (see https://help.github.com/articles/using-pull-requests/#initiating-the-pull-request).