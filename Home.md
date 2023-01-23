Welcome to the ubuntu-on-docker-nmes wiki!

## Step1. ##

## Step2. Download and edit docker setting files ##
<img src="https://raw.githubusercontent.com/shingohayashida/ubuntu-on-docker-nmes/main/wiki/figs/docker_00.png" width="300" />

## Step3. Build and run a docker container ##

## Step4. Stop a docker image ##

## Step5. GUI on Ubuntu container
### Windows ###
* If you want to forward the X-Window to your host, you need to install Xming-mesa and Xming-fonts from here. You can download both “Public Domain Releases” versions without payment.
<img src="https://raw.githubusercontent.com/shingohayashida/ubuntu-on-docker-nmes/main/wiki/figs/gui_00.png" width="300" />

* Start "XLaunch" app and make sure "Display number" is "0".
<img src="https://raw.githubusercontent.com/shingohayashida/ubuntu-on-docker-nmes/main/wiki/figs/gui_01.png" width="300" />

### Mac ###
* See the following link.
  * https://gist.github.com/cschiewek/246a244ba23da8b9f0e7b11a68bf3285


## Step6. Virtual Studio Code (VSCode) ##
### Install VSCode and extensions ###
* Download VSCode here: https://code.visualstudio.com/ 
* Install docker extensions: Go to Extensions on the sidebar. Then search and install the following extensions.
  * **Docker**
  * **Dev Containers**
<img src="https://raw.githubusercontent.com/shingohayashida/ubuntu-on-docker-nmes/main/wiki/figs/vscode_00.png" width="300" />

### Login to Ubuntu ###
* You can login to Ubuntu on Docker you built if the docker container is running.
  * **Remote Explorer** on the sidebar> Select **Containers** > Attach to the **ubuntu** container
<img src="https://raw.githubusercontent.com/shingohayashida/ubuntu-on-docker-nmes/main/wiki/figs/docker_01.png" width="300" />

* You can pull out the terminal from the border between the blue bar and the black region at the bottom. It may require quite precise mouse control☹. If you want to open a file (e.g. quick_check.py), just command a “code quick_check.py” here. Try to check if the essential libraries are available by “python3 quick_ckech.py”.
<img src="https://raw.githubusercontent.com/shingohayashida/ubuntu-on-docker-nmes/main/wiki/figs/docker_02.png" width="300" />

### Jupyter notebook on VSCode ###
* If you want to open Jupyter notebook, you need to install the following extensions to the docker container. 
  * **Python**
  * **Jupyter**
* After the installation, let’s try to run “example-k-means.ipynb” by pushing “Run All”.
<img src="https://raw.githubusercontent.com/shingohayashida/ubuntu-on-docker-nmes/main/wiki/figs/docker_03.png" width="300" />
