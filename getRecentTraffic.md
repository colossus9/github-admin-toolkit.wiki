The **getRecentTraffic** script will use the **Preview** endpoint of the GitHub API to gather traffic statistics for repositories that you own. It can currently only be run on **github.com** repositories that you have **admin** privileges on.

If you only specify an **organization**, then the output will iterate over each public repository and provide traffic info for each, as well as a summary at the end. If you specify both an **organization** and **repository**, traffic info will be displayed from only that repository.

To run **getRecentTraffic**:

1. Choose a github.com **owner** and/or **repo** that you are listed as an admin.

2. To get a traffic info summary for a GitHub **organization**, use the following sample command as a guide:

    ```
    ./github-admin-toolkit.sh --server github.com --owner git getRecentTraffic
    ```

3. To get a traffic info summary for a GitHub **organization/repository**, specify both as options using the following sample command as a guide:

    ```
    ./github-admin-toolkit.sh --server github.com --owner git --repo git getRecentTraffic
    ```

Remember to use the **help** option with `-h|--help` for a list of additional options you may wish to try, including **proxy** `-p|--proxy` and **debug** `-d|--debug` modes.