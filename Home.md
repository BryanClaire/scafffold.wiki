#  Overview
The scaffold project is to create a reusable set of key files for any Python project. This can be referenced for any cloud based Python project. Having this framework/scaffold will allow for CI/CD later as these can easily be incorporated into containers. 

## Set Up
### Set Up New Git Repo for your project

### Establish SSH (Secure Shell Protocol) so that your dev environment can interact with your Git repo

1. Establish SSH Keys to provide to Git repo
user:~/environment $ _ssh-keygen -t rsa_
hit enter x3
_Your public key has been saved in /home/ec2-user/.ssh/id_rsa.pub._

2. Print out your SSH key to copy to Git:
_cat /home/ec2-user/.ssh/id_rsa.pub_

3. Copy string

4. Go to Git Account settings (not project) and add new SSH. Paste string

5. Back to development environment. Enter into shell script _git clone git@github.com:BryanClaire/scafffold.git   (I SPELLED IT WRONG)

6. Change directory cd back to scaffold ... cd scafffold/

### In development environment (AWS Cloud 9 for example) create the scaffold files:
 
## Makefile 
The makefile holds a series of "recipes" for you projects. 

in shell -  touch MakeFile

## Code Scripts - e.g. script.py

In shell  touch hello.py

## Test - Test Scripts e.g. test.py

In shell touch test_hello.py

## Requirements - requirements.txt

In shell touch requirements.txt

## Virtual Environment 
A python virtual environment isolates code to specific directory. 

git remote -v  -- see the name of project

To set up virtual environment:
environment/scafffold (main) **$ python3 -m venv ~/.scaffold**
notes:
-m  = module
venv = virtual environment module
~/ = my home directory



## RECAP - Shell Scripts
`ec2-user:~/environment $ git clone git@github.com:BryanClaire/scafffold.git`
`Cloning into 'scafffold'...`
`The authenticity of host 'github.com (140.82.112.4)' can't be established.`
`RSA key fingerprint is SHA256:nThbg6kXUpJWGl7E1IGOCspRomTxdCARLviKw6E5SY8.`
`RSA key fingerprint is MD5:16:27:ac:a5:76:28:2d:36:63:1b:56:4d:eb:df:a6:48.`
`Are you sure you want to continue connecting (yes/no)? yes`
`Warning: Permanently added 'github.com,140.82.112.4' (RSA) to the list of known hosts.`
`remote: Enumerating objects: 4, done.`
`remote: Counting objects: 100% (4/4), done.`
`remote: Compressing objects: 100% (4/4), done.`
`remote: Total 4 (delta 0), reused 0 (delta 0), pack-reused 0`
`Receiving objects: 100% (4/4), done.`
`ec2-user:~/environment $ cd scaffold/`
`bash: cd: scaffold/: No such file or directory`
`ec2-user:~/environment $ cd scafffold/`
`ec2-user:~/environment/scafffold (main) $ ls`
`README.md`
`ec2-user:~/environment/scafffold (main) $ touch MakeFile`
`ec2-user:~/environment/scafffold (main) $ touch hello.py`
`ec2-user:~/environment/scafffold (main) $ touch test.py`
`ec2-user:~/environment/scafffold (main) $ touch test_hello.py`
`ec2-user:~/environment/scafffold (main) $ touch requirements.txt`
`ec2-user:~/environment/scafffold (main) $ python3 -m venv ~/.scafffold`
`ec2-user:~/environment/scafffold (main) $ source ~/.scafffold/bin/activate`
`(.scafffold) ec2-user:~/environment/scafffold (main) $ which python`
`alias python='python3'`
        `~/.scafffold/bin/python3`
`(.scafffold) ec2-user:~/environment/scafffold (main) $ `


## Push Code to Git Hub

user:~/environment/scafffold (main) $ git status

_(.scafffold) ec2-user:~/environment/scafffold (main) $ git status_
_On branch main_
_Your branch is up to date with 'origin/main'._

_Untracked files:_
  _(use "git add <file>..." to include in what will be committed)_
        _MakeFile_
        _hello.py_
        _requirements.txt_
        _test.py_
        _test_hello.py_

nothing added to commit but untracked files present (us
git add * to add all untracked files


Commit locally -- git commit -m "adding initial structure"

(.scafffold) ec2-user:~/environment/scafffold (main) $ git config --global user.name "Bryan Claire"
(.scafffold) ec2-user:~/environment/scafffold (main) $ git config --global user.email bryan.claire@gmail.com
(.scafffold) ec2-user:~/environment/scafffold (main) $ 


Ctrol O
Ctrl V
commit local


git push
