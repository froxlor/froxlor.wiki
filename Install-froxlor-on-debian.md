## 1. Edit apt sources

In order to install Froxlor on Debian we need to add the repositories first:

```
apt-get -y install apt-transport-https lsb-release ca-certificates
echo "deb https://debian.froxlor.org $(lsb_release -sc) main" > /etc/apt/sources.list.d/froxlor.list
```

## 2. Approve key for Froxlor

Now add and approve the key for the Froxlor packages:

    apt-key adv --keyserver pool.sks-keyservers.net --recv-key FD88018B6F2D5390D051343FF6B4A8704F9E9BBC

## 3. Update package list

To update your package list and upgrade your system to latest, enter the following command:

    apt-get update && apt-get upgrade

## 4. Install Froxlor

Install Froxlor together with all needed packages (e.g. webserver):

    apt-get install froxlor

## 5. Proceed with installation and configuration

Note: be sure your webserver's webroot is `/var/www/`. If not, just adjust the default-vhost config of the webserver to point to `/var/www/`, restart/reload webserver and keep reading :)

Now follow the general installation documentation starting with *step 3*:
*[Install froxlor from tarball](Install-froxlor-from-tarball)*