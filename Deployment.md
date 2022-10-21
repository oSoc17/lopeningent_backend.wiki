1. Install PostgreSQL
You can probably find some more detailed guide for this [somewhere else](http://www.stuartellis.name/articles/postgresql-setup/)
```
$ sudo apt update && upgrade -y
$ sudo apt install -y postgresql
$ sudo passwd postgres
$ su postgres -c "psql"
$ ALTER USER postgres PASSWORD xxxxx
# \q
```

2. Install dependencies
```
$ sudo apt update && upgrade -y
$ sudo apt install -y libncurses5-dev python2.7-dev libffi-dev libgeos-dev libspatialindex-dev python3-pip osmosis curl
$ curl -sSf https://sh.rustup.rs | env -u CARGO_HOME sh -s -- --no-modify-path --default-toolchain 1.20.0
$ source "$HOME/.cargo/env"
```

3. Clone repo
```
$ git clone https://github.com/oSoc17/lopeningent_backend
```

4. Install python dependencies
```
$ cd lopeningent_backend/server
$ pip install -r requirements.txt
```

5. Compile the rust source code
```
$ cd lopeningent_backend/server
$ cargo build --release
```

6. Load the database schema
```
$ cd lopeningent_backend/data
$ psql --user postgres < lopeningent_schema.sql
```

7. Run the data preprocessing algorithm and populate the database
```
$ ./update.sh
```

8. Start the server
```
$ cd ../server
$ #gunicorn server.wsgi --bind localhost:8000 --workers 1 --timeout 300
$ ./deploy.sh
```