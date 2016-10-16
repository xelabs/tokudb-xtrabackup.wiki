### Summary
Build is same as Percona Xtrabackup 2.4, the details please refer to:   
https://www.percona.com/doc/percona-xtrabackup/2.4/installation/compiling_xtrabackup.html

### Compiling
`
cmake -DBUILD_CONFIG=xtrabackup_release -DWITH_BOOST=extra/boost -DWITH_MAN_PAGES=OFF && make -j4
`

### Installation
`
make DESTDIR=<your-xtrabackup-install-dir> install
`