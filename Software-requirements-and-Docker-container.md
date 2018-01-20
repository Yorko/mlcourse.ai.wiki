:arrow_down: *Scroll down for the Russian version* :arrow_down:

# Software requirements
Generally, installing the latest [Anaconda 3](https://www.anaconda.com/download/) distribution will suffice (it contains `NumPy`, `Pandas`, `Sklearn` and lots of over libraries). However, some other packages are also used – `Xgboost` and `Vowpal Wabbit` to name a couple. Installing these on Windows might be painful.

# Docker
All necessaty software is already installed and distributed in a form of a [Docker container](https://hub.docker.com/r/festline/mlcourse_open/). Instruction:

 - install [Docker](https://docs.docker.com/engine/installation/)
 - in case of Windows you might need to [turn on virtualization](http://www.sysprobs.com/disable-enable-virtualization-technology-bios) in BIOS
 - clone and download the [mlcourse_open](https://github.com/Yorko/mlcourse_open) repository
 - cd in terminal into `mlcourse_open`
 - execute `python run_docker_jupyter.py`. First time it might take 5-10 minutes
 - optionally, you can add some more installations to the [Dockerfile](https://github.com/Yorko/mlcourse_open/blob/master/Dockerfile) file, build locally the Docker image (`docker build -t <tag_name> .`) and run `python run_docker_jupyter.py -t <tag_name>`
 - go to `localhost:4545`
 - execute all cells in notebook [check_docker.ipynb](https://github.com/Yorko/mlcourse_open/blob/master/docker_files/check_docker.ipynb) to make sure all the libraries are installed and work fine

Typically, Docker containers need a lot of disk space
- *docker ps* – list all containers
- *docker stop $(docker ps -a -q)* – stop all containers
- *docker rm $(docker ps -a -q)* – remove all containers
- *docker images* - list all docker images
- *docker rmi \<image_id\>* – remove a docker image

Docker [documentation](https://docs.docker.com/engine/getstarted/) is full of concise and clear examples. 

# Инструкция по установке Docker-контейнера

В курсе используются тетрадки `Jupyter`, библиотеки `Pandas`, `Sklearn`, `Xgboost`, `Vowpal Wabbit` и некоторые другие. Все это можно не устанавливать, а использовать Docker-контейнер (требования: около 4 Гб места на диске, 4 Гб RAM). [Введение](https://habrahabr.ru/post/310460/) в Docker. Рекомендуется тем, кто использует Windows, c \*NIX проще самостоятельно установить необходимое (см. [Dockerfile](https://github.com/Yorko/mlcourse_open/blob/master/Dockerfile)). 

Инструкция:
- скачать данный репозиторий
- на Windows скорее всего придется [включить](http://www.sysprobs.com/disable-enable-virtualization-technology-bios) в BIOS виртуализацию, если раньше не использовали виртуальные машины или Docker
- установить [Docker](https://docs.docker.com/engine/installation/)
- перейти в командной строке/терминале в скачанный каталог mlcourse_open
- выполнить `python run_docker_jupyter.py`. Первый раз это займет 5-10 минут (в зависимости от скорости соединения) - docker-образ скачается с [hub.docker](https://hub.docker.com/r/festline/mlcourse_open/)
- при желании можно добавить установку дополнительных библиотек в [Dockerfile](https://github.com/Yorko/mlcourse_open/blob/master/Dockerfile), собрать локально образ Docker: `docker build -t <tag_name> .` и выполнить `python run_docker_jupyter.py -t <tag_name>`
- открыть localhost:4545
- далее можно выполнить тетрадку [check_docker.ipynb](https://github.com/Yorko/mlcourse_open/blob/master/docker_files/check_docker.ipynb) и убедиться, что нужные библиотеки подключаются

Контейнеры Docker, как правило, занимают много места на диске.
- *docker ps* – посмотреть весь список контейнеров
- *docker stop $(docker ps -a -q)* – остановить все контейнеры
- *docker rm $(docker ps -a -q)* – удалить все контейнеры
- *docker images* - посмотреть весь список образов
- *docker rmi \<image_id\>* – удалить ненужный образ

Доступная и понятная [документация](https://docs.docker.com/engine/getstarted/) Docker с примерами
