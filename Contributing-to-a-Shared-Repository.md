*Reference: https://akrabat.com/the-beginners-guide-to-contributing-to-a-github-project/*

- Press the "fork" button in this repository. This will create a copy of the repository in your own Github account.

- You need to clone a copy locally from your forked repository:

  **Before clone this repository, read [Wiki: Clone This Repository without Download Large Files](https://github.com/dlacombejr/3GIMBALS/wiki/Clone-This-Repository-without-Download-Large-Files).**

  ```shell
  $ git clone https://github.com/$YOUR_GITHUB_ID/3GIMBALS.git
  ```

- You need to set up a new upstream remote that points to the original project"

  ```shell
  $ cd 3GIMBALS
  $ git remote add upstream https://github.com/dlacombejr/3GIMBALS.git
  ```

  Now you should have two remotes for this project on disk:
  - **origin** which points to your Github fork of the project. You can read and write to this remote.
  - **upstream** which points to the main project's Github repository. You can only read from this remote.

- You need to put your work on its own branch:

  ```shell
  $ git checkout master
  $ git pull upstream master && git push origin master
  $ git checkout -b $YOUR_BRANCH_NAME
  ```

- Once you make the change, and commit the change to your local branch, you need to push your branch to the **origin** remote and then create a Pull Request (PR) to the **upstream** remote.

  **Before pushing a Jupyter Notebook, read [Wiki: Version Control of Jupyter Notebook](https://github.com/dlacombejr/3GIMBALS/wiki/Version-Control-of-Jupyter-Notebook).**

  To push a new branch:

  ```shell
  $ git push -u origin $YOUR_BRANCH_NAME
  ```

  This will create the branch on your Github project. The **-u** flag links this branch with the remote one, so that in the future you can simply type **git push origin**.

- Swap back to the browser and navigate to your fork of the project, you'll see that your new branch is listed at the top with a "Compare & pull request" button.

  Click this button, you'll open a pull request page. Ensure the "base fork" points to the correct repository and branch.

  Press the "Create pull request" button and you're done.

- The maintainers will review your work, either request changes or merge it. During this period, any new commit & push of changes will be shown in the same PR.