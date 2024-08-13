1. After you’ve installed Docker, you can download the HIV-64148 Pipeline from Docker repository running this command in your terminal.

    ```bash
    docker pull minamini/hiv64148:latest
    ```

2. Check the installation with `docker run` command.

    ```bash
    docker run --rm minamini/hiv64148:latest hiv64148 -h
    ```

    You should see help message printed as a result.

3. The pipeline has been successfully installed.