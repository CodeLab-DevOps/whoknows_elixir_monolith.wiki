In this project, there exist one Main branch, a 'Single source of truth'. From main branch, ther's a dev branch (developer branch), which is the working branch and is responisble for realise versions. Feature branches stems from the dev branch so all new features always are seperated from the main branch.

Thus:
Master: Main production branch housing stable release ready code. 
Develop: Contains new features and bug fixes. 
Feature: Developers initiate feature branches from the develop branch to implement new features or address bugs. Upon completion, they integrate the changes from the feature branch into the develop branch. 
Release: Prior to a new release, a release branch is created from the develop branch. This branch is used to combine new features and bug fixes for the release. Upon completion, developers merge the changes from the release branch into both the develop and main branches.

<img width="580" height="268" alt="image" src="https://github.com/user-attachments/assets/54660d3f-c22d-43fa-95d5-d23db8e666d6" />
