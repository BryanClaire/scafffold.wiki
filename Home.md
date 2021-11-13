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

4. 

### In development environment (AWS Cloud 9 for example) create the scaffold files:
   


## Makefile 
The makefile holds a series of "recipes" for you projects. 

## Code Scripts - e.g. hello.py

## Test - Test Scripts e.g. test.py

## Requirements - requirements.txt

## Virtual Environment 
A python virtual environment. 

