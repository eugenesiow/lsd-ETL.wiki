## Postgres

### Setting up PG on the Raspberry Pi 2

Based on the [guide](http://raspberrypg.org/2015/06/step-5-update-installing-postgresql-on-my-raspberry-pi-1-and-2/) from raspberrypg.org.

1. `echo "deb-src http://apt.postgresql.org/pub/repos/apt/ wheezy-pgdg main" | sudo tee /etc/apt/sources.list.d/pgdg.list`
2. `wget -qO - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -`
3. Update the package list: `sudo apt-get update`
4. Upgrade the system `sudo apt-get upgrade`
5. `sudo apt-get install build-essential fakeroot`
6. Install dependencies

	```
	sudo apt-get build-dep postgresql-9.4
	sudo apt-get build-dep postgresql-common
	sudo apt-get build-dep postgresql-client-common
	sudo apt-get build-dep pgdg-keyring
	```
7. Compile (this will take awhile, if possible, use [screen](https://www.rackaid.com/blog/linux-screen-tutorial-and-how-to/))

	```
	cd /tmp
	apt-get source --compile postgresql-9.4
	apt-get source --compile postgresql-common
	apt-get source --compile postgresql-client-common
	apt-get source --compile pgdg-keyring
	```
8. Create a local repo with PG

	```
	sudo mkdir /var/local/repository
	echo "deb [ trusted=yes ] file:///var/local/repository ./" | sudo tee /etc/apt/sources.list.d/my_own_repo.list
	cd /var/local/repository
	sudo mv /tmp/*.deb .
	dpkg-scanpackages ./ | sudo tee Packages > /dev/null && sudo gzip -f Packages
	```
9. `sudo apt-get update`
10. `sudo apt-get install postgresql-9.4`
11. Check if its installed successfully `psql --version`