# Create Your Own Git Branch
1. Clone the repo if you haven't already

    `git clone https://github.com/kylekaracadag/2022-2023-Stocks-Prediction.git`


2. If you want to see all the branches use this command:

   `git branch --list`

3. to make your own branch, type

    `git checkout -b <your-branch-name-here>`

4. push your branch to the remote repository

    `git push -u origin <your-branch-name-here>`


5. Enter your username

**NOTE:**
It's also going to ask for a password, but if you enter a password it's not going to work. You have to create a GitHub "personal access token."
go to [this site](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token#creating-a-token)

6. follow the steps.
7. Enter your token instead of your password.

Then you should have made a new branch.

# .gitignore
In your branch I recommend creating a .gitignore file. You can search up a tutorial for it but the TL;DR is that you put in the names of files you don't want git to worry about. So if your stonks project folder has random junk in it you don't want to show up when you go to commit changes, add it to .gitignore.

Example:
```
__pycache__
```
This means git won't track your `__pycache__` folder, because it's something local to your machine and doesn't need to be added to the project's codebase.
See a sample python .gitignore [here](https://github.com/github/gitignore/blob/main/Python.gitignore)

Feel free to edit this wiki if something is incorrect.