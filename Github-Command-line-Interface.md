# Description
This page will serve as a reference for how to use git along with examples.  Also the git flow of this project will be described below.  All of the examples shown were done on the Linux command line.  Please feel free to make any corrections and/or additions as long as a helpful edit message is left along with the edit.  Git on with it! <p>

Always remember that anything you are doing locally on your machine does not affect the GitHub repository **unless** you do a **push**, so feel free to experiment with creating branches, deleting branches, editing files, merging, and anything else locally.

[Official Git Documentation](https://git-scm.com/doc)

# Examples and Explanations

- **Clone the GitHub repository to your local machine.**  
$ git clone https://github.com/Zclarkwilliams/Drone2_LS_Capstone.git

- **Add global user name and email.**  
$ git config --global user.name "username"  
$ git config --global user.email "email"  

- **Add local user name and email (these will override your global settings).**  
$ cd pathto/toplevel/gitrepo  
$ git config user.name "username"  
$ git config user.email "email"  

- **Allow credential helper to tell Git to cache username and password (default timeout).**  
$ git config --global credential.helper cache

- **Allow credential helper to tell Git to cache username and password (specified timeout in seconds).**  
$ git config --global credential.helper 'cahce --timeout=3600'

- **Create a local branch to work on a new feature or bugfix.**  
$ git checkout -b  <branch_name>

- **Find out which branch you are on and what local branches you have (\* denotes current branch).**  
$ git branch  
&nbsp;&nbsp;\* master  
&nbsp;&nbsp;&nbsp;&nbsp;new\_feature\_branch

- **Check the status of your current branch. This will show files that are staged(green) or unstaged(red) for committing.**    
$ git status

- **Add an edited/new file to be staged (this is the same for directories).**  
$ git add  <filename>

- **Add all \.v files to be added.**  
$ git add \*.v

- **Commit all staged files locally and sign the commit message**  
$ git commit -s

# Adding new files/directories to our repository

- **Clone our GitHub repository.**
$ cd "/pathto/location/you/want/it/to/live"  
$ git clone https://github.com/Zclarkwilliams/Drone2_LS_Capstone.git  
$ cd Drone2_LS_Capstone

- **Create and checkout a new branch to work on a new feature or bugfix.**  
$ git checkout -b  <branch_name>

- **Create a new directory to store our source files.**  
$ mkdir src  
$ cd src

- **Create new files and make edits to it until you are happy.**  
$ vim i2c.v  
$ vim pid.v

- **Stage the src directory and its files to be committed.**  
$ git add src

- **Commit the changes locally. This will open an editor to create a commit message.**  
$ git commit -s

- **Push your changes to a branch in the remote repository (on GitHub).**  
$ git push origin  <branch_name>

- **Goto to our GitHub repo and submit a pull request.**  
The repository is set up so you can push directly into master but *please do not push code directly into master*.

# Updating your pushed branch in response to review comments

- **Change to the directory of your locally cloned repository**  
$ cd /path/to/local/git/repo  

- **Check which branch you are currently on**  
$ git branch     

- **Switch to the branch that you are updating**  
$ git checkout  <branch_name>   

- **Make changes in response to review comments or to fix something**   
$ vim  \<filename\>  (make edits, then save file)  

- **Add an edited to be staged (this is the same for directories).**  
$ git add  <filename(s)>  

- **Ammend your commit to incorporate these changes**  
$ git commit --amend  

- **Push your branch up to GitHub again**  
$ git push origin <branch_name>  

# If you want to pull down somebody else's branch that they have a pull request on
- **Change to the top level of the repo**  
$ cd /pathto/Drone2_LS_Capstone  
- **Fetch the most recent branches from GitHub**  
$ git fetch --all  
- **Checkout the branch that you want to review (i.e. add_test_case_to_i2c)**  
$ git checkout add_test_case_to_i2c


# Wiki Syntax
[Markdown Syntax Cheatsheet](https://enterprise.github.com/downloads/en/markdown-cheatsheet.pdf)