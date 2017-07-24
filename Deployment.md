1. Install PostgreSQL
You can probably find some more detailed guide for this [somewhere else](http://www.stuartellis.name/articles/postgresql-setup/)
```
$ sudo apt update && upgrade -y
$ sudo apt install -y postgresql
$ sudo passwd postgres
$ su postgres -c "psql"
$ ALTER USER postgres PASSWORD xxxxx
```

2. Install dependencies
```
$ sudo apt update && upgrade -y
$ sudo apt install -y libncurses5-dev python2.7-dev libffi-dev libgeos-dev libspatialindex-dev python-pip osmosis curl
$ curl -sSf https://sh.rustup.rs | env -u CARGO_HOME sh -s -- -y --default-toolchain 1.18.0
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