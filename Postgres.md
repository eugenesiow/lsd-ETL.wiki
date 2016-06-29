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

### Setting up cstore_fdw (column store) for PG

[cstore_fdw](https://github.com/citusdata/cstore_fdw.git) is a column store for PG using the foreign data wrapper.

1. `git clone https://github.com/citusdata/cstore_fdw.git`
2. `sudo apt-get install protobuf-c-compiler`
3. `sudo apt-get install libprotobuf-c0-dev`
4. Add the postgres bin directory to the path (replace `/usr/lib/postgresql/9.5/bin/` if you have postgres installed in a different directory) and then make and install cstore_fdw

    ```
    PATH=/usr/lib/postgresql/9.5/bin/:$PATH make
    sudo PATH=/usr/lib/postgresql/9.5/bin/:$PATH make install
```
5. Edit your postgresql.conf file, usually at `/etc/postgresql/9.5/main/postgresql.conf`, adding this line

    ```
    shared_preload_libraries = 'cstore_fdw'    # (change requires restart)
    ```
6. Restart postgres
7. You can now create foreign cstore_fdw tables in PG.

    ```
    -- load extension first time after install
    CREATE EXTENSION cstore_fdw;


    -- create server object
    CREATE SERVER cstore_server FOREIGN DATA WRAPPER cstore_fdw;


    -- create foreign table
    CREATE FOREIGN TABLE customer_reviews
    (
        customer_id TEXT,
        review_date DATE,
        review_rating INTEGER,
        review_votes INTEGER,
        review_helpful_votes INTEGER,
        product_id CHAR(10),
        product_title TEXT,
        product_sales_rank BIGINT,
        product_group TEXT,
        product_category TEXT,
        product_subcategory TEXT,
        similar_product_ids CHAR(10)[]
    )
    SERVER cstore_server
    OPTIONS(compression 'pglz');
    ```