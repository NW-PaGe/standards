# Reproducibility

Data and Code Democratization - how to make your code reproducible

Author

Frank Aragona

Published

Sunday, the 9th of April, 2023

Modified

Wednesday, the 2nd of December, 2026

## **Objectives**

- Data and Code Democratization
- Github Codespaces
- Package reproducibility with virtual environments
- Github Releases
- Documentation

## Data and Code Democratization

Data and code in our repositories need to be accessible to end users and developers. There should be no bottlenecks or difficulties with installing software, executing code, finding documentation, and using test datasets.

The goal is for any user to run code without needing to install anything on their personal machine and run your code with minimal set up. This may not be possible in every scenario, but there are tools available in Github to make this possible for the majority of our repos.

## Github Codespaces

[Github Codespaces](https://github.com/features/codespaces) are virtual machines (VMs) owned by Github that are connected to each repository. They let a user open the repo in a browser IDE (Integrated Development Environment) and execute the code in that environment. There is no set up or installation necessary for them.

The VMs are free for up to 60 hours a month of use and there are more hours added for Github users with paid memberships. 60 hours/month should be plenty for our purposes. Users are responsible for their own Codespace, so if they go over the limit they will be responsible for adding more hours and paying for the service.

### Open a Codespace

At the root of the repo, click on the **Code** drop down button

1.  On the right there is a tab called Codespaces.
2.  Click the **+** sign and a Codespace will launch

![](images/codespace.png)

open up a codespace

This will open up a VS Code window in your browser. There are also options to open up a Jupyter Notebook or Jetbrains IDE (Pycharm). You can also install an Rstudio IDE into the codespace. It will look something like this - note that the repository is already linked and checked out into the codespace:

![](images/codespace_vscode.jpg)

VS Code IDE in Github Codespaces

Here you can install most software. You can also customize the Codespace so that whenever someone opens one in your repo it will come with software pre-installed. More on that in the devcontainers section

### Devcontainers

[Devcontainers](https://docs.github.com/en/codespaces/setting-up-your-project-for-codespaces/adding-a-dev-container-configuration/introduction-to-dev-containers) are a way to install software into a Codespace so that whenever a user opens up the Codespace they won’t need to install anything themselves. Making a container can be a little tricky, so we’ve made Github templates that have devcontainers already made. See [templates](../tools/templates.llms.md). There are R, Python, and general default templates. These containers will install R, Rstudio, Python, and all the packages in the repo’s virtual environments (venv, conda, pip, renv, etc) so that the user can run all the code in your repo within a couple minutes.

To set up a devcontainer for yourself;

1.  Click on \`Code \> Codespaces \> Configure dev container

![](images/devcontainer.jpg)

2.  This will make a folder named `.devcontainer` at the root of your repo
3.  In that folder it will make a file named `devcontainer.json`
4.  On the right there is a searchable marketplace for software to add to your container

![](images/devmarket.jpg)

5.  Each one comes with instructions on how to add the software to the `.devcontainer.json`

For more information about Codespaces, [see the guides here](../tools/codespaces.qmd)

## Virtual Environments

Virtual Environments are another great way to make sure aspects of your repo are reproducible. They are commonly used to record package versions that the code/project uses. For more on virtual environments, [please see the venv guide.](../tools/renv.llms.md)

## Github Releases

Github Releases save code snapshots, versions, and changelogs of your repo. They are a great way for end users and developers to use different versions of their code and visualize changes that happened with each version. Please see the [Github Releases guide](../tools/release.llms.md) for more information.

## Documentation

Your code should be well documented so that end users (and developers) can understand what code is doing, how to install the software, and the utility of the project.

In general, you should have a README.md file in your repo that explains at least a high level summary of the code in the repo and what it does, how to install the code, outputs, and how to contribute to the repo. In addition, it may be a good idea to make a Github Page (a static website hosted in your repo) that explains the code in more detail. [See the documentation guides here.](../tools/how_to.llms.md)

Having a Github Page is necessary if you have a package. Consider using software like `pkgdown` for R or `quartodoc` for Python (or other related software that helps link code to your documentation automatically). [See more about package documentation here.](../tools/pkgdoc.llms.md)

Back to top
