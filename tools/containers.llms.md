# Create & Deploy Containers

Author

Affiliations

Frank Aragona [](mailto:frank.aragona@doh.wa.gov)

Washington Department of Health

Data Integration/Quality Assurance

Published

Tuesday, the 1st of December, 2026

Modified

Wednesday, the 2nd of December, 2026

## Outline

- Create containers using Podman
- Deploy the containers to GitHub Container Registry
- Use the containers to build compute in Databricks

## Create a Container

To create a container, it’s common to use Docker or Podman. I’m using Podman in WSL2 (Windows Subsystem for Linux, you should be able to install it in Windows) because Windows has always given me issues with Docker. WSL2 runs linux out of a terminal, so it’s way easier to just build a container there.

### 1: Set up a Dockerfile

A Dockerfile is a blueprint for Podman or Docker to create a container. You install software here. There are many options, but I only use a few basic ones to install the software I need. See [docker docs](https://docs.docker.com/learn/content/write-your-first-dockerfile/) for more.

When you have WSL2 installed, open an Ubuntu terminal.

- Install podman

``` bash
sudo apt update && sudo apt install podman
```

- Create a folder:

``` bash
mkdir container && cd container
```

- Create a file called `Dockerfile`

``` bash
touch Dockerfile
```

- Use `nano` or `vim` to edit the file.

## nano

``` bash
nano Dockerfile
```

## vim

``` bash
vim Dockerfile
```

> **TIP:**
>
> To type in vim, press “i” for interactive mode, then when you’re done editing press “esc” and “:wq” for write and quit. If you get stuck, press “esc” then type “:q!” and enter to quit the program and go back to a terminal

### 2: Edit the Dockerfile

If you are going to use the container in Databricks, choose a pre-existing Docker image from Databricks to base your container off of, and then match the version to your compute version in Databricks.

Go into Databricks Compute to see a list of runtimes:

![](images/dbx_create_compute.png)

For example, if your compute uses the 18.3 LTS runtime, use that in your Dockerfile like the first line below:

``` bash
FROM databricksruntime/standard:18.3-LTS

# Install uv
COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/

# Install Python dependencies
RUN uv pip install \
    --python /databricks/python3/bin/python \
    --no-cache \
    "databricks-sdk>=0.113.0" \
    "duckdb>=1.5.3" \
    "polars>=1.32.3" \
    "pyarrow>=21.0.0" \
    "pycap>=2.7.0" \
    "pyyaml>=6.0.2" \
    "sparkpl>=2.0.1" \
    "wadoh-raccoon>=0.4.3" \
    "wadoh-subtyping>=0.4.0"
```

> **NOTE:**
>
> I’ve found that 18 LTS works with 18.3 LTS.

Note, you can put exact packages here. You can also COPY files from your renv.lock and make the dockerfile restore from your machine instead of manually writing out every single file that you need. I’ll post more on that in the future.

### 3: Create an Image

An image is a built snapshot of the software you specified in the Dockerfile. You can run the image to create a container.

1.  Create a private image. First log into github in the terminal - You need a token to do this.

Go into Developer Settings \> Tokens (classic) and create a classic token with `write:packages` checked. Leave this token open because we will imput it into Databricks at the end as well

![](images/dbx_token.png)

Now log into github container registry with your username and the token:

``` bash
podman login ghcr.io
```

2.  Build the image. Put it in `doh-epi-coders/name-of-your-container`

``` bash
podman build -t ghcr.io/doh-epi-coders/respnet-subtyping:latest .
```

3.  Push the image to GitHub Container Registry in the DOH-EPI-Coder’s org

``` bash
podman push ghcr.io/doh-epi-coders/respnet-subtyping:latest
```

## Create Databricks Compute with the Container

1.  Edit your compute like normal and match the runtime:

![](images/dbx_create_compute.png)

2.  In the Advanced Section, click Docker and check `Use your own Docker container`

3.  input the URL to your private container in DOH-EPI-Coders `ghcr.io/doh-epi-coders/respnet-subtyping:latest`

4.  Authenticate it

Since it’s a private container, input your GitHub username and you need a GitHub token. The token needs to be a classic token, and needs to have read:package privileges. Leave everything else blank for the token.

![](images/dbx_create_compute2.png)

## View your container

You can find your container in the DOH-EPI-Coders GitHub Org [under Packages](https://github.com/orgs/DOH-EPI-Coders/packages).

Now your packages should be installed every time you run your compute. You should not need to install anything yourself. If you do, something went wrong.

Back to top
