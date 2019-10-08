Hello there! You've probably found this page because you're interested in getting involved with the satellites software team. This guide is going to show you how to get started on contributing to the project, starting with how to get set up with GitHub. Not only do we keep track of all our work on here, but git is an extremely useful tool for software development, so let's get started! If you're already familiar with how to use git, feel free to skip ahead.

If you have any questions along the way, feel free to slack message `@Natalie Cygan` or ask in `#satellites-software`. Gitty Up!

### Git what?
***
Git is a a version control software that lets you track and revisit previous versions of code (basically time travel). If you've ever encountered the issue where you have multiple versions of the same document saved to your desktop with the names "my_assignment.txt", "my_assignment1.txt", "my_assignment32.txt", "my_assignment_FINAL2.txt", and so on, or have told yourself "my code was working earlier, but now it's not and I want to get it back!," git is the solution for that.

Similar to how git is great for managing different versions of code across time, it is also great for managing different versions of code across _users_, which makes it perfect for team collaboration on code projects. One such way to manage all the changes in projects for a team is to use a version control hosting service, with GitHub being one of the most prominent examples (which is what we're using!). 

### Installing git
***
The first step to take is to get git set up on your machine. To check if you already have git installed, open up a terminal window and type `git`. If you get a message along the lines of `git: command not found`, then you'll need to install it. If this is the case, follow one of the following links for instructions on how to install git, specific to your operating system:

[Installing git on Mac](http://git-scm.com/download/mac)

[Installing git on Windows](http://msysgit.github.io/)

[Installing git on Linux](http://git-scm.com/book/en/Getting-Started-Installing-Git)

Slack message `@Natalie Cygan` if you have difficulty installing git

### Using Git
***
Now that you have git installed, let's learn a bit about how to use it. To begin a quick example, go ahead and open up a terminal window, and navigate to a directory, or folder, that you want to use version control on. You can do this by using the `cd` command. If we want to set up git version control for this directory, we can use:
`git init` 

You won't need to use this for working on the sats repository however, because the `git clone` command will do this for you when you're trying to make a copy of a repository found online:

`git clone git@github.com:[github repo url]`

When working with GitHub repositories, there are four different layers to be aware about:
1. **Workspace**: This represents the actual folder/directory containing the code files that you can modify, create, and delete to your pleasure. These are all stored _locally_ on your computer.
2. **Index**: The index tracks files in your workspace and maintains a single snapshot that will update as your workspace does. If you add new files to a repository, you must use the `git add` command to make sure that they get tracks because the index only tracks files it knows exist after all. `add` is your way of telling the index to pay attention to a new file:

    `git add <filename of file to be added>`

    If you want to add all new files and changes to the index:

    `git add --all`
3. **Local Repository/Commits**: The local repository layer, known as your commits, is a collection of snapshots of the directory accumulated over time. This stores a history of these snapshots, and you can easily revert to any of these if the future changes are undesirable. 

    The `git commit` command allows you to turn the current state of the index layer into a new commit in this layer. When using it, you also need to type a short, descriptive message about the changes you made:

    `git commit -m "<meaningful message goes here>"`

4. **Remote Repository**: The remote repository is very similar to the local commit layer, except this stores a lifelong history of commits across users. In our case, this remote repository is hosted on GitHub, where other users can add their own updates to the code. Once you've made a local commit and wish to update the remote repository, you can use `git push` to do so. 

Now, as other users make updates and you wish to obtain the most recent version of the repository on your computer, you can use the `git pull` command. This takes the most recent snapshot of the repository and merges it with your existing workspace, which also makes it safe for you to push your code to the GitHub repository.


![git diagram](https://i.stack.imgur.com/MgaV9.png)

Some good workflow tips when contributing to a GitHub repository include:
* When you begin your work session, `git pull` to update your local workspace with the most recent version of the code.
* Make edits to your code, and commit often as you improve your code.
* When you finish a work session, make sure to commit and push your changes to the remote repository so others users can pull the most up-to-date version of the project and continue working on it.


### Setting up your GitHub Account
***
Head over to [GitHub](https://github.com/) (this site) and make an account.

### Other cool resources
***

[A Simple Guide to git](https://rogerdudler.github.io/git-guide/)

[Learn Git Branching](https://learngitbranching.js.org/)

[Git GUI Clients (use a GUI window instead of terminal)](https://git-scm.com/downloads/guis)

