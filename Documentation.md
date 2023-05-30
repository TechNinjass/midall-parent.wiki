:closed_book: Devops

This repository contains the documentation of each DevOps item implemented in the FATEC project with Midall during the 5th semester of the Database course. It provides a detailed description of each item, explaining our DevOps workflow, methodologies used, tools used, technologies chosen, and much more.

<details>
  
**<summary>Branchs</summary>**
  
:ringed_planet: Branch Versioning
Managing branch versioning is an important practice for team software development, and GitHub is a source code hosting platform that provides tools for managing this process. GitHub allows you to create new branches from the main branch, work on changes, and then merge the changes back into the main branch when they are ready.

<details>

<summary>Main</summary>

The main branch is the primary one of the project and contains the most recent and stable code that has been tested and approved for production. To ensure the integrity of the main branch, it is protected against direct changes, allowing only merge requests from the develop branch.
Additionally, code review policy is a recommended practice to ensure the quality and security of code in software projects. Thus, when a pull request is opened to merge into the main branch, the author cannot approve the request. It is necessary for at least two people who are not the author of the pull request to review and approve the changes before merging them with the main branch. This helps to ensure that the added code is of high quality, compatible with the existing code, and free of critical errors.

</details>

<details>

<summary>Develop</summary>

The develop branch is used for the ongoing development of the project. It is created from the main branch and is used as an environment for developers to integrate their features. When a feature is completed, it is merged into the main branch.
Like the main branch, the develop branch is protected against direct changes. To integrate new features into the develop branch, it is necessary to open a pull request and wait for code review by at least one person who is not the author of the pull request. Additionally, the author of the pull request cannot approve the request to ensure review by other developers. This helps to ensure that the added code is of high quality, compatible with the existing code, and free of critical errors before it is merged into the main branch.

</details>

<details>

<summary>Feature</summary>

Feature branches are created from the updated develop branch and are used to develop new features or fix specific project bugs. It is important to note that each feature branch should correspond to only one specific feature.
After the feature is completed, the feature branch is merged back into the develop branch through a pull request, and code review is essential to ensure that the changes are of high quality and in line with project guidelines. It is recommended that at least one person reviews and approves the changes before merging them with the develop branch.
This practice helps to maintain a clear history of the development of each feature and to avoid conflicts in the code. Additionally, the use of feature branches helps to maintain an organized and efficient development process, enabling greater efficiency and quality in project development.
The naming convention for creating feature branches is "feature-<task number>". This convention helps to easily identify the origin and purpose of each branch, making communication and collaboration among team members more efficient.

</details>
  
</details>

<details>

**<summary>Continuous Integration</summary>**
 
:gear: CI
Continuous integration (CI) is the practice of automating the integration of code changes from multiple contributors into a single software project. It’s a primary DevOps best practice, allowing developers to frequently merge code changes into a central repository where builds and tests then run. Automated tools are used to assert the new code’s correctness before integration.
A source code version control system is the crux of the CI process. The version control system is also supplemented with other checks like automated code quality tests, syntax style review tools, and more.  
  
We configure our CI (Continuous Integration) based on our project requirements using GitHub Actions, a native tool of GitHub. We have set up two CI workflows, one for the front-end and another for the back-end, ensuring that certain steps are validated before merging the code.
  
<details>

<summary>CI Front-End</summary>

Our CI file

```yml

name: Vue.js CI

on:
  push:
    branches:
      - '*'
  pull_request:
    branches:
      - main
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v2
      - name: Install dependencies
        run: npm install
      - name: Build
        run: npm run build
      - name: Test
        run: npm run test  
  
```
  
The "Vue.js CI" workflow is triggered on both push events to any branch and pull requests targeting the "main" branch. It consists of a single job named "build" that runs on an Ubuntu operating system.

The job includes the following steps:

"Checkout code": This step checks out the source code from the repository.
"Install dependencies": This step installs the project dependencies using npm.
"Build": This step builds the Vue.js project using the specified build command (npm run build).
"Test": This step runs the tests for the Vue.js project using the specified test command (npm run test).
By configuring these steps, the CI workflow ensures that the code is built successfully and passes the defined tests during the CI process.
  
</details>

<details>
 
<summary>CI Back-End</summary> 

Our CI file

```yml

name: Python application

on:
  push:
    branches:
      - '*'
  pull_request:
    branches:
      - '*'

permissions:
  contents: read

jobs:
  build:

    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3
      - name: Set up Python 3.10
        uses: actions/setup-python@v3
        with:
          python-version: "3.10"
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
      - name: Lint with flake8
        run: |
          flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics
          flake8 . --count --exit-zero --max-complexity=10 --max-line-length=127 --statistics
      - name: Sort imports with isort
        run: |
          isort .
      - name: Test with pytest
        run: |
          pytest
  
```

The "Python application" workflow is triggered on both push events to any branch and pull requests targeting any branch. It grants read permissions to access the contents of the repository. The workflow includes a single job named "build" that runs on an Ubuntu operating system.

The job consists of the following steps:

"Checkout": This step checks out the source code from the repository.
"Set up Python 3.10": This step sets up the Python environment and installs Python version 3.10.
"Install dependencies": This step upgrades pip and installs the project dependencies listed in the requirements.txt file.
"Lint with flake8": This step performs linting on the source code using flake8 and displays statistics and source code issues.
"Sort imports with isort": This step sorts imports in the source code using isort.
"Test with pytest": This step is left incomplete. You would need to add the command(s) to run your tests with pytest in this section.
By configuring these steps, the CI workflow sets up the Python environment, installs dependencies, performs linting, sorts imports, and is intended to run tests using pytest. This helps ensure the quality and correctness of the Python application during the CI process.  

</details

 Both CI configurations utilize GitHub Actions as the CI/CD tool, allowing for automation and validation of key steps in the development process. By incorporating these CI workflows into the project, developers can ensure that changes are tested, validated, and meet the necessary requirements before merging them into the main codebase. This improves the overall reliability and stability of the software being developed.
  
</details
