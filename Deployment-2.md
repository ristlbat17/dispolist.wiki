# Preparation

## 1. Docker / Docker Compose Offline Installation
The following software should be downloaded in advance
* docker CE engine (offline)[https://docs.docker.com/install/linux/docker-ce/binaries/]
* docker compose (install instructions)[https://docs.docker.com/compose/install/]

## 2. Extend Disk Space Ubuntu VM
By default the vm `teplasweb1` has only 12 gb available space therefore you'll need to extend at least to 50 gb (expand disk space)[https://www.geoffstratton.com/expand-hard-disk-ubuntu-lvm]

## 3. Get Docker Image
Make sure you change the release and build numbers to current ones.

```powershell
docker pull ristl17/dispolist:20190509.1
```
```text
20190509.1: Pulling from ristl17/dispolist
Status: Downloaded newer image for ristl17/dispolist:20190509.1
```

## 4. Copy Docker Image to USB Drive
Show docker images.

```powershell
docker image ls
```
```text
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
ristl17/dispolist   20190509.1          96cae877152d        14 hours ago        337MB
```

Change directory. For example
```powershell
E:
```

Copy image to directory.
```powershell
docker save -o dispolist ristl17/dispolist:20190509.1
```

## 5. Copy Docker Image to Ubuntu VM
In order to copy the files you'll need to plug in the usb stick and then copy the files to a local disk and then use `pscp` or `WinSCP` for copying the files to the targe machine. For example

```bash
pscp -r -i C:\Temp\ trpadmin@teplasweb1:/usr/trpadmin/
```

# Deployment Process

## 1. Load the images from file
```bash
sudo docker load -i dispolist
```
```text
Loaded image: ristl17/dispolist:20190509.1
```

## 2. Update Compose File
Update image release and build number inside docker compose file if necessary.
```bash
sudo nano docker-compose.yml
```

## 3. Run the new Version
```bash
sudo docker-compose up -d
```
```text
dispolisten-software_dispolistdb_1_a76f5c2ace82 is up-to-date
Recreating dispolisten-software_dispolist_1_ff8d453b5bae ... done
```