The **getContributors** script will get a list of contributors for the specified **organization** or **repository**. 

If you only specify an **organization**, then the output will iterate over each public repository and provide contributors for each, as well as a summary at the end. If you specify both an **organization** and **repository**, contributor details will be displayed from only that repository. An HTTP 404 (Not Found) error may be thrown if you attempt to get data from a private repository.

To run **getContributors**:

1. Navigate to the directory where the repository is cloned.

2. To get a contributor summary for a GitHub **organization**, use the following sample command as a guide:

    ```
    ./github-admin-toolkit.sh --server github.com --owner git getContributors
    ```

3. To get a contributor list for a GitHub **organization/repository**, specify both as options using the following sample command as a guide:

    ```
    ./github-admin-toolkit.sh --server github.com --owner git --repo git getContributors
    ```

Remember to use the **help** option with `-h|--help` for a list of additional options you may wish to try, including **proxy** `-p|--proxy` and **debug** `-d|--debug` modes.