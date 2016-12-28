The **listUserForks** script will get a list of forks for the specified **repository**. 

An HTTP 404 (Not Found) error may be thrown if you attempt to get data from a private repository. If this happens, then you will be prompted to provide an **auth token** and it will automatically try the request again.

To run **listUserForks**:

1. Navigate to the directory where the repository is cloned.

2. To get a contributor summary for a GitHub **organization**, use the following sample command as a guide:

    ```
    ./github-admin-toolkit.sh -s github.com -o docker -r datakit listUserForks
    ```
