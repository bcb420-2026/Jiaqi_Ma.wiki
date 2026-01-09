### 1. Objective

***
1.1 Initiate student repo & wiki\
1.2 Install & setup docker

### 2. Estimate duration

***
2 hours

### 3. Progress

***
* [User Repo](https://github.com/bcb420-2026/Jiaqi_Ma) & [Wiki](https://github.com/bcb420-2026/Jiaqi_Ma/wiki) initiated
* `Docker Version 4.55.0 (213807) x86_64 for windows` installed from [dockerdocs](https://docs.docker.com/desktop/setup/install/windows-install/)
* New image of [bcb420-base-image:winter2026](https://hub.docker.com/r/risserlin/bcb420-base-image) pulled by running with default parameters
```
docker pull risserlin/bcb420-base-image:winter2026
```
* New image ran by running with default parameters
```
docker run -e PASSWORD=changeit  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2026
```

***

My mechine spec:\
OS: Windows 11 25H2 (64 bit)\
Cpu: 11th Gen Intel(R) Core(TM) i7-1165G7 @ 2.80GHz (2.80 GHz)\
WSL: WSL2 Ubuntu version 0.2.1