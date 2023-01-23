Welcome to the ubuntu-on-docker-nmes wiki!

## Step1. ##
* [Download Docker Desktop](https://www.docker.com/)
* Open Windows PowerShell(Windows) or Terminal(Mac) and try to check with [hello-world](https://hub.docker.com/_/hello-world).
  * `$ docker pull hello-world`
  * `$ docker run hello-world`
  * **Caution!** `$` means you are in bash script. Do not copy this character;)
* You can find **IMAGE ID** and **CONTAINER ID** by following commands.
  * `$ docker images`
  * `$ docker ps -a`
* If you want to delete an image and a container of "hello-world", execute the following commands.
  * `$ docker rm -f {CONTAINER ID}`
  * `$ docker rmi {IMAGE ID}`

<img src="https://raw.githubusercontent.com/shingohayashida/ubuntu-on-docker-nmes/main/wiki/figs/docker_00.png" width="600" />

## (Optional) Step2. GUI on Ubuntu container
### Windows ###
* If you want to forward the X-Window to your host, you need to install **Xming-mesa** and **Xming-fonts** from here. You can download both **Public Domain Releases** versions without payment.
<img src="https://raw.githubusercontent.com/shingohayashida/ubuntu-on-docker-nmes/main/wiki/figs/gui_00.png" width="600" />

* Start **XLaunch** app and make sure **Display number** is **0**.
<img src="https://raw.githubusercontent.com/shingohayashida/ubuntu-on-docker-nmes/main/wiki/figs/gui_01.png" width="600" />

### Mac ###
* See the following link.
  * https://gist.github.com/cschiewek/246a244ba23da8b9f0e7b11a68bf3285

## Step3. Download and edit docker setting files ##
* Download this repository.
  * `$ git clone https://github.com/shingohayashida/ubuntu-on-docker-nmes.git`
* Open Windows **PowerShell(Windows)** or **Terminal(Mac)** and move to ubuntu in the downloaded file.
* Edit docker-compose.yml to suit you. At least, the following four lines must be set by your hands.
  * **USERNAME**
  * **PASSWORD**
  * **TIMEZONE**
  * **volumes**
    * Setting for sharing the directory in the docker container to your Windows or Mac.
    * This directory will not be deleted at closing the docker container. **I highly recommend you to work inside the directory you set here.**
    * Example for Windows: "C:/Users/hayashida/ubuntu_home:/home/shingo"
    * Example for Mac: "/Users/jeanne/Documents/Teaching/KCL_UG_Projects/Group3rdYear2022-23/Code/:/home/jeanne"
* '(A path on Windows or Mac):(A path on Ubuntu in the docker container)'
  * (Optional) If you want to install PyTorch and PyTorch Lightninig, please replace `Dockerfile_ubuntu22.04` to `Dockerfile_ubuntu22.04_PyTorch_cpu`.

<img src="https://raw.githubusercontent.com/shingohayashida/ubuntu-on-docker-nmes/main/wiki/figs/docker_01.png" width="600" />

## Step4. Build and run a docker container ##
* Build a docker image. You must be on `ubuntu` having `docker-compose.yml`. It takes 5 minutes on my laptop.
  * `$ docker compose up -d`
* Make sure the docker container running healthy.
  * `$ docker ps -a`
* Start a bash shell on Ubuntu. You can exit Ubuntu by `exit`.
  * `$ docker exec -it ubuntu-vm-1 /bin/bash`
* Copy a check script to the docker container.
  * `$ docker cp ../ml_examples/quick_check.py ubuntu-vm-1:/home/your_username/` or `$ cp ../ml_examples/quick_check.py (a directory you set at volumes in docker-compose.yml)`
* You can use three type of editors: *Nano*, *Emacs* and *Vim*
<img src="https://raw.githubusercontent.com/shingohayashida/ubuntu-on-docker-nmes/main/wiki/figs/docker_02.png" width="600" />

* Make sure you get the scatter plot on a pop-up window and "All liberaries are available!" at closing the plot.
  * `$ python3 quick_ckeck.py`
<img src="https://raw.githubusercontent.com/shingohayashida/ubuntu-on-docker-nmes/main/wiki/figs/docker_03.png" width="600" />

## Step5. Stop a docker image ##
* Stop the docker container.
  * `$ docker compose down`
  * **Warning!** All settings and files outside the shared directries (you set at volumes in docker-compose.yml) will be reset at stopping.


## Step6. Virtual Studio Code (VSCode) ##
### Install VSCode and extensions ###
* Download VSCode here: https://code.visualstudio.com/ 
* Install docker extensions: Go to Extensions on the sidebar. Then search and install the following extensions.
  * **Docker**
  * **Dev Containers**
<img src="https://raw.githubusercontent.com/shingohayashida/ubuntu-on-docker-nmes/main/wiki/figs/vscode_00.png" width="600" />

### Login to Ubuntu ###
* You can login to Ubuntu on Docker you built if the docker container is running.
  * **Remote Explorer** on the sidebar> Select **Containers** > Attach to the **ubuntu** container
<img src="https://raw.githubusercontent.com/shingohayashida/ubuntu-on-docker-nmes/main/wiki/figs/vscode_01.png" width="600" />

* You can pull out the terminal from the border between the blue bar and the black region at the bottom. It may require quite precise mouse control☹. If you want to open a file (e.g. quick_check.py), just command a “code quick_check.py” here. Try to check if the essential libraries are available by “python3 quick_ckech.py”.
<img src="https://raw.githubusercontent.com/shingohayashida/ubuntu-on-docker-nmes/main/wiki/figs/vscode_02.png" width="600" />

### Jupyter notebook on VSCode ###
* If you want to open Jupyter notebook, you need to install the following extensions to the docker container. 
  * **Python**
  * **Jupyter**
* After the installation, let’s try to run “example-k-means.ipynb” by pushing “Run All”.
<img src="https://raw.githubusercontent.com/shingohayashida/ubuntu-on-docker-nmes/main/wiki/figs/vscode_03.png" width="600" />
