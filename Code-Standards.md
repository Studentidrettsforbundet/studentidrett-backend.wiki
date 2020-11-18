# Code Standards Back End
The back end of the project is developed using Python with Django and Django REST Framework, with a PostgreSQL-database. The practices chosen for code standard were initially based on previous experience from the team members, but with input from the customer about their approach to best-practice the code standards became a lot clearer for the team. 

All variables and functions are written with snake-case, while classes are written with Pascal-case. 

## Comments Conventions
The team tries not to write comments and focus on self-explanatory code. For complicated functions or deviations from a best-practice a comment or similar documentation should be provided as to give context. 

##  Formatting Conventions
The team has been recommended to use libraries called \textit{iSort}, \textit{Flake} and \textit{Black} which provide automatic linting and formatting of the code. These libraries are set up to check commits locally as well as running on builds in GitHub Actions. \textit{Prettier} should also be installed in the IDE of preference as to provide as pretty formatting as possible while writing code. 

## Django Conventions
The team should strive to use as many general components included with Django REST Framework that satisfies the requirements, as to not make the back-end logic over-complicated.

## Test Conventions
All tests are placed in their corresponding folder for the model of which it tests. Each test class should describe the model it tests, and each test case should have a name beginning with test and then describes the action and parameters which is tested. 

## Git Conventions
All branches have dashes between words, and is as short as possible but long enough to explain them. Depending on the purpose for the branch the name of the branch should appropriately begin with either "feat" for features, "task" for tasks that are part of a feature, "fix" for fixes and "design" for design improvements, before a front-slash and then an appropriate name describing the purpose of the branch. The git commit messages is as short as possible and written in imperative.

## Pull requests
Describe what the pull request (PR) does, Assign other team members as reviewers, and assign yourself to the pull request. Minimum one approval is needed before a merge, and the person that created the PR will merge the branch. Always squash commits, and delete the branch when done.

## FileSstructure conventions
The file structure is shown below.

-.github \
--workflows \
-app \
--app \
--cities \
--clubs \
--groups \
--interest \
--questionnaire \
--search \
--sports \
--teams \
-config \
--django \
--elasticsearch \
--nginx

The content of each model within the app-folder is the result of using the built-in command \verb|python manage.py startapp| which creates a folder with content exemplified by the cities-folder shown below.

-cities \
--migrations \
---0001_initial.py \
---0002_auto_20201005_2318.py \
---0003_auto_20201007_1140.py \
---0004_auto_20201020_1223.py \
---__init__.py \
--__init__.py \
--admin.py \
--apps.py \
--models.py \
--permissions.py \
--serializers.py \
--tests.py \
--urls.py \
--views.py