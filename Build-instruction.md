Get the PostgreSQL 8.1.4 source file [here](http://ftp.postgresql.org/pub/source/v8.1.4/postgresql-8.1.4.tar.gz)

Extract it

Copy these modified files from this repo into the respective source folder:


    cp createplan.h postgresql-8.1.4/src/backend/optimizer/plan
    cp execnodes.h postgresql-8.1.4/src/include/nodes
    cp nodeHashjoin.c postgresql-8.1.4/src/backend/executor
    cp nodeHash.c postgresql-8.1.4/src/backend/executor

Before configuring, you may need to get zlib and readline

    sudo apt-get install zlib1g-dev
    sudo apt-get install libreadline6-dev

Configure. Here postgres will be installed into the `pgs` folder. Note that you need to disable a compiler optimization, otherwise you won't be able to initdb later.

    cd postgresql-8.1.4
    ./configure --prefix=/home/chin/Desktop/postgresql-8.1.4/pgs --enable-debug -enable-depend CC="gcc -fno-aggressive-loop-optimizations"

Install

     make
     make install

Initialize the database

    cd postgresql-8.1.4/pgs/bin
    ./initdb -D ../data

Modify the `postgresql.conf` file in the `pgs/data` folder, disable other join methods other than hashjoin. Remember to remove the # at the beginning of the line.

    enable_mergejoin = off
    enable_nestloop = off

Start the server

    cd postgresql-8.1.4/pgs/bin
    ./postmaster -D ../data

On another terminal, start the client

    cd postgresql-8.1.4/pgs/bin
    ./psql postgres -p 5432

### Useful stuffs

Stop the server

    cd postgresql-8.1.4/pgs/bin
    ./pg_ctl stop -mimmediate -D ../data

Cleanup

    make clean
    rm -rf pgs

Reload configuration file

    select pg_reload_conf();
    


