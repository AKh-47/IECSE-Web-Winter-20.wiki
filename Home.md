# Welcome to Winter Bootcamp 2020

The goal of this bootcamp is to get you familiar with the fundamentals of web development. The skills you learn here are the building blocks for any web project. The bootcamp consists of 5 weeks. Each week will have a small task that you will need to complete to solidify your skills.
By the end of this bootcamp you will be familiar with HTML, CSS, and JavaScript.


# Git and Github

* Git is an open-source system, that is used for version control while developing software. It is used for tracking changes, and is meant for easy collaborations.
* Github is where you can host your git repositories, and collaborate using git on the internet. Github can be used from the browser or from the git command line.

Refer to the [wiki](https://github.com/AKh-47/IECSE-Web-Winter-20/wiki/Introduction-to-Git-and-GitHub) for a detailed explanation

# Visual Studio Code

We Highly recommend using VS Code with its live compiler extension for web development.

Instal it from their official [website](https://code.visualstudio.com/)

Set up Live Server by going through this [article](https://www.freecodecamp.org/news/vscode-live-server-auto-refresh-browser/)

# Setting up this repository on your computer

* Open the Terminal in your project's location if you're using Mac or Linux. Windows users can open Git Bash which is a terminal installed along with Git(Right-click and click on Git Bash here).
* Clone the repository using  `git clone https://github.com/AKh-47/IECSE-Web-Winter-20.git`
* Move to this directory using `cd IECSE-Web-Winter-20`

* Create a new branch with your name using the command `git checkout -b <branch-name>`, with branch name in format <first-name>"-"<last-name>. eg.- `git checkout -b <your-name-here>`

* All commits should be made to your own branch, **Never commit to master**. To prevent this always check what branch you're on before committing any changes, the command to check current branch `git branch`, the command to checkout(change to) a branch, `git checkout <branch-name>`

* To pull solutions after they are uploaded to master, change branch to master and do a git pull.<br/>
`git checkout master`
`git pull origin master`

* Make Sure to switch back to your own branch after viewing the solutions

# Task Submission 

* Open Git Bash in your project folder and run the following commands to make a folder for each week<br/>
Example:
```
mkdir week1
cd week1
code .
```

* After your task is done you need to push it to GitHub
* Make sure you are in the root of your project and not in your week folder before running these
* Add files to be committed using the command `git add .` (the "." after add means all files in the current directory will be added)
* Add a descriptive commit message for the same. Command- `git commit -m "<message>"`. Mention any errors or issues in the code in the commit message, if any.
* Finally, push your code. command - `git push origin <branch-name>`

```
git checkout -b <your-name-here> // you only need to run this command once, to create your branch
git checkout <your-name-here>	// to make sure you are in your own branch
git add .	// adds all files and subfolders to be committed in the current directory
git commit -m "message"
git push origin <your-name-here>
```
* All tasks will be posted on the [wiki](https://github.com/AKh-47/IECSE-Web-Winter-20/wiki)
* Do not hesitate to DM your mentors regarding any doubts you may have
* Onwords to [Week 0](https://github.com/AKh-47/IECSE-Web-Winter-20/wiki/Week-0)
