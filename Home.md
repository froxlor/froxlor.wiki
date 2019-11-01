# Froxlor Server Management Panel

## 1. General installation / update
| Type | Install | Update |
| ---- | ------- | ------ |
| Tarball (tar.gz) | [installation](Install-froxlor-from-tarball) | [update](Updating-Froxlor) |
| Debian (deb) | [installation](Install-froxlor-on-debian) | `apt-get update && apt-get upgrade` |
| Ubuntu (deb) | [installation](Install-froxlor-on-ubuntu) | `apt-get update && apt-get upgrade` |
| Gentoo (ebuild) | [installation](Install-froxlor-on-gentoo) | `emerge --sync && emerge -uDN @world` |
| Git source (testing only!) | [installation](Install-froxlor-from-git-sources) | `cd /var/www/froxlor; git pull; composer install` |

## 2. Configuration of services

- Overview

## 3. Different PHP interfaces (optional)

- Apache2
   - [FCGID handbook](apache2-with-fcgid)
   - [PHP-FPM handbook](apache2-with-php-fpm)
- Nginx
   - [PHP-FPM handbook](nginx-with-php-fpm)


## 4. Development / froxlor related

* [Domain bulk action documentation (import of domains)](Domain-import-documenation)