Getting to Know Git
===

This project will walk you through getting to know Git and Github by walking through...

1. [Creating a project on your computer](https://github.com/Pitt-CSC/learn-git/wiki/Beginner-Project:-Basic-Git#1-creating-a-new-project)
2. Stage and committing files
3. Revert changes that you made to your project
4. Branching your project and merging branches
5. Storing changes on Github

**Note:** When the guide refers to executing a command, it means to do so in the command line.  On a Mac, you'll want to use Terminal or [iTerm 2](http://iterm2.com). On Windows, you should be using the Git Bash program that's installed if you follow [these instructions](https://github.com/Pitt-CSC/learn-git/wiki/Installing-Git:-Windows#graphical-installer-recommended).

***

# Vocabulary

Some terms to be aware of while reading through these instructions

**Directory**
- A folder on your computer

**Home folder**
- The folder on your computer that most of your personal files are kept in
- In OSX systems, this folder can be found at `/Users/*your-user-name*/`
- In Windows systems, this folder can be found at `/c/Users/*your-user-name*/`

***

# Steps

## 1. Creating a New Project

The first thing that we'll want to do is create a new project to be tracked by Git.  To start off, open your command line program and enter the following commands:

```bash
mkdir projects
cd projects
mkdir git-beginner-project
cd git-beginner-project
```

What this does is create a new folder called `projects` inside your home folder, step inside of it using the `cd` command, then do the same with the `git-beginner-project` folder.

Now that we have a place to create your project, we want Git to set itself up to track the files inside this folder.  To do that, we run the following command:

```bash
git init .
```

This tells Git to `init`, or initialize, a new project inside the current directory (which is refered to by a `.`).

If you see a message like this:

```bash
Initialized empty Git repository in c:/Users/alex/projects/.git/
```

Then you're all set!