# 5. Git script version-control tool

[Git](https://git-scm.com/) is a very useful manager tool for software version. In simple words, it handles for you the work of defining different versions of your work (that you do when for example name your files thesis_1.doc, thesis_final.doc, thesis_final_2.doc and so on).

Git has the following advantages:

* Make control version easier (when used in combination with coding practices).

* Allow sharing scripts (reproducibility) and collaborative working.

* Provide a backup when used with repositories like [GitHub](https://github.com) and [GitLab](https://gitlab.com/).

* Give acknowledgment to your work.


## 5.1. Git installation

Download Git from the following links according to your proper OS system:

* [Git for Windows](https://git-scm.com/download/win). Link for downloading Git software for Windows from official web page.

* [Git for Linux](https://www.atlassian.com/git/tutorials/install-git#linux). Tutorial on how to install Git. In a Linux shell terminal type:

```
sudo apt-get update
sudo apt-get install git
```

Test the git version to check proper installation:

```
git --version
```

## 5.2. A look on Github

Github is a repository for software development coupled to git version-control tool. Go to [GitHub](https://github.com) web page and create an user account if you have not. You can have a glance on git repositories by searching keywords in the left upper panel of the Git page.

Next, create a new repository using following instructions:

* Click on the + button in upper right Github page and select 'New repository'.

* Fill out the form with repository details as repository name (=dataScienceCourse2019), description and so. Mark the 'Initialize with a README' option. Finally clik on 'Create repository'.


## 5.3. Getting a local copy of the repository

Next, we need to clone the repository in your local system (your computer). Do it by typing:

* Clik on Repositories -> dataScienceCourse2019 (or wharever you have called). You will see your empty repository with a single file called README.md 

* Locate the green button 'Clone or download' and click on it. This will open an option to copy a HTTPS address. Copy the address.

* Open a shell terminal (there is a power shell option in Windows as well). Type:

```
## Substitute <https_address> with the HTTPS address from YOUR repository
git clone <https_address>    
```
For example: 

```
git clone https://github.com/caramirezal/dataScienceCourse2019.git
```

If the cloning process is correct a folder with the name dataScienceCourse2019 (or your choosed name) with the same composition of the GitHub repository will be created. You can now add files to your working folder.


## 5.4. Essential Git commands

For a simple example, we will edit the README.md file with an 'Hola, GitHub' message and update the changes in our brand new repository.

* Edit the README.md with any text editor (possibly Rstudio) and save the changes.

* In a shell terminal (you can use power shell in Windows) type the following commands:

```
## Add file so Git get notice of the change
git add README.md

## Commit the added file with a message explaining changes done in the README.md file
git commit -m 'my first commit for GitHub'

## Push your changes
git push origin master
```

The last command will upload your changes in GitHub repository, you can now see the changes in your web browser by refreshing your repository. You will see the added line in the presentation README section.

NOTE: When pushing changes to GitHub for the first time you need to identify yourself by using the following commands:

`git config --global user.email "you@example.com"`

`git config --global user.name "Your Name"`

NOTE: Above shown commands can also be used in Windows through Git BASH tool when installed.

## 5.5. Making versions

Let's create a new version of the work we did. Instead of editing our previous changes we will create a different version so all that we did before will not be lost but will remain as a different version.

Git has a tree structure where branches represent your commited versions. The following command creates a branch (version) and switch to it.

```
git checkout -b myFirstVersion
```

See the new branch using:

```
git branch
```

Push the version to GitHub repository:

```
git push origin myFirstVersion
```

Now you can see the branch in Github at your web browser. Edit your local README.md file with the string 'My first Git version', then push your changes as before:

```
git add README.md

git commit -m 'my first Git version'

## push the changes to myFirstVersion branch instead of the default master branch
git push origin myFirstVersion
```

Look at the changes in your GitHub repository in your web browser.

Finally, when testing is useful to make changes in a new version until you are sure your modifications are safe. Then, you can go back to the main stream of the work and update that changes. You can do that by making a merge of the new version with the master version. Just

```
## Use checkout to locate your branch to the destination version you want to merge
git checkout origin master

## Merge a version to the current branch
git merge myFirstVersion
```

See the changes in your GitHub repository.
  
## Additional sources

* [Git no bullshit](http://rogerdudler.github.io/git-guide/). Really great introduction to the essentials of git.

