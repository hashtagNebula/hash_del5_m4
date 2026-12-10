# Data Engineer L5 - Module 4 (Day 3)

## Database Design Excersise

Tables Required:
* Customers
* Orders
* Products

Capture relationships. Convert up to 2NF. Use VSCode and Git to upload work to repo. 

## List of files produced in the day 3 session:

* /Day 3/createDB.sql - contains SQL code to create tables
* /Day 3/database_diagram.dbml - contain ERD diagram code
* /Day 3/database_diagram.png - Screenshot of current ERD (from code provisioned)
* readme.md - a file containing basic information about repo and stretch goals work. 

## Stretch 1:

A file with SQL code has been added to the repo.

## Stretch 2:
N/A - already shared by instructor.

## Stretch 3:

Methods of authenticating within the enterprise environment.

One of the auth methods to GitHub in an enterprise would be linking SSH key to SSO Identity or (more secuely) linking the private user account with SSO identity. This would be done via IdP (Identity Provider) The control to specific repos can then be managed from enterprise side and removing user from an enterprise doesn't revoke access to all contributions made by user to repos that aren't  part of enterprise.

Another method would be provisioning brand new account to all the employees who need access to repos, where (in order to login / auth) user need to use actual SSO login to access the site.

## Advanced Stretch Task

Look into advanced ways of storing secrets within GitHub Repos.

GitHub offers  secret manager that's built in the repos. Requires write access to the repo and all secrets are encrypted. 

* Secrets are not forkable.
* Secrets require GitHub subscription. Free repos exclused.
* Secrets are reffered to with placeholders like: ${{secret_name}} 
* Maximum size of a secret is 48kB
* Larger files can technically be stored in encrypted files, however there is a risk of accidentally printing content. 



##
##
##

>Learner: Marcin Wietrzycki

>Date: 2026-12-10