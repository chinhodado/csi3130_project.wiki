Get the PostgreSQL 8.1.4 source file [here](http://ftp.postgresql.org/pub/source/v8.1.4/postgresql-8.1.4.tar.gz)

Extract it

Copy these modified files from this repo into the respective source folder:


    cp createplan.h postgresql-8.1.4/src/backend/optimizer/plan
    cp execnodes.h postgresql-8.1.4/src/include/nodes
    cp nodeHashjoin.c postgresql-8.1.4/src/backend/executor
    cp nodeHash.c postgresql-8.1.4/src/backend/executor

Configure. Note that you need to disable a compiler optimization.

    ./configure --prefix=/home/chin/Desktop/postgresql-8.1.4/pgs --enable-debug -enable-depend CC="gcc -fno-aggressive-loop-optimizations"

Install

     make
     make install

Initialize the database

    cd postgresql-8.1.4/pgs/bin
    ./initdb -D ../data

Modify the `postgresql.conf` file in the pgs/data folder, disable other join methods other than hashjoin

    #enable_mergejoin = off
    #enable_nestloop = off

Start the server

    ./postmaster -D ../data

### Useful stuffs

Stop the server

    ./pg_ctl stop -mimmediate -D ../data

Cleanup

    make clean
    rm -rf pgs
    


