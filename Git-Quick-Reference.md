## Basics

**Setting Initial Global Configurations**

Following 2 commands set username & email which are used by Git globally.
  ```
  $git config --global user.name "Ilker YILMAZ"
  $git config --global user.email "ilker@gmail.com
  ```
**To list all global configuration of git;**

  ```
  $git config --global --list
  ```

**To create a new git project without a source**

  ```
  $git init fresh-project
  ``` 
 
  where "fresh-project" is the name of the project

**To add files to be tracked by git**

```
$git add file.txt
```

**To commit changes**

```
$git commit -m "short description of the commit"
```

**To add git to an existing project**

Go into the project directory and give following commands;

to initialize git in the project directory

```
$git init .
```

to add all files to be tracked by git in the project directory 

```
$git add .
```

**To list the all files tracked by git**

```
$git ls-files
```

**To see git commit history with details**

```
$git log
```

**To check the status of the git**

```
$git status
```

The above command tells us, which branch we are on, if our branch is up-to-date and also whether our "working tree" is clean or has something to commit 

## Working with Remote Repositories (GitHub)

**To clone a project from GitHub**

```
git clone https://github.com/accountname/reponame.git
```

**To put work into remote repo**

```
$git pull origin master
```

```
$git push origin master
```

## Branching

**To create a new branch**

```
$git branch mynewbranch
```

**To list all branches including remote branches**

```
$git branch -a
```

**To switch branches**

```
$git checkout mynewbranch
```

**To create a branch and immediately switch to it**

```
$git branch -c mynewbranch
```

**To delete a branch**

```
$git branch -d mynewbranch
```

## Rebasing

## Stashing