# Git 101

## 0. If you don't have git installed, go to 
         https://git-scm.com/download/

## 1. Open Terminal if you're on a mac or VS code. CMD for Windows.

## 2. Go to the folder where you're cloning the repository

    2a. cd is the command to choose a directory <br>
    2b. mkdir makes a new directory

![Fig 2](https://i.imgur.com/pSSSBql.png)

### 3. Here's where you clone the repository. Enter the following command:

        git clone https://github.com/nashvillefcc/local-weather-app/

You should see the following if the clone was successful:

![Fig 3](https://i.imgur.com/sNv81KY.png)

### 4. Branching (Here's some reading because this is important)

Branches are used to develop features isolated from each other. The master branch is the "default" branch when you create a repository. However, you'll be making merge requests to the development branch _ONLY_. All of the coding you'll be doing will be in a branch you create for a specific ticket. When that ticket is resolved you may request a merge back to the 'develop' branch.

    4a. create a new branch named "branchityMcBranchsteen" (or whatever you want to call it) and switch to it using
       git switch -c branchityMcBranchsteen  (-c is the command to create)
    4b. switch back to development
       git switch develop
    4c. and delete the branch
       git branch -d branchityMcBranchsteen  (-d is the command to delete a branch)

![Fig 4](https://i.imgur.com/EaALp4V.png)


### 5. Add & Commit

For the sake of demonstration, I have re-created the branch branchityMcBranchsteen and in it made a new directory which contains a text file. 

    5a. When you have made some progress with your code, it is always favorable to push it to your branch. 
       git add <filename> (specifies a file to stage to be pushed)
       git add . (includes all modified files in branch)
    5b. This is the first step in the basic git workflow. To actually commit these changes use:
       git commit -m "Commit message"
    5c. Now the file is committed to the HEAD, but not in your remote repository yet.
       git push origin <branch>

![Fig 5.](https://i.imgur.com/v3XH1Ss.png)




