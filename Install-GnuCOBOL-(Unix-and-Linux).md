[[Home]] -> [[User Guide]] -> [[Install GnuCOBOL (Unix and Linux)]]

##### Install prerequisite packages

```shell
sudo apt-get -y -f install \
    build-essential \
    linux-headers-$(uname -r) \
    dkms \
    aptitude \
    libgmp3-dev \
    libtool \
    libdb-dev \
    ncurses-dev \
    libncurses-dev
```

##### Install Berkeley DB

Follow the instructions at http://www.linuxfromscratch.org/blfs/view/svn/server/db.html.

##### Install GNU Cobol

```shell
mkdir -p "$HOME/.cobol"
pushd "$HOME/.cobol"
wget -O gnu-cobol.tar.gz http://sourceforge.net/projects/open-cobol/files/latest/download/gnu-cobol/1.1/gnu-cobol-1.1.tar.gz
tar xvfz gnu-cobol.tar.gz
cd gnu-cobol-1.1
./configure --with-db
make
make check > make-check-output
sudo make install
# workaround for known problem - make puts libcob.so.1 in the wrong directory
sudo ln -s /usr/local/lib/libcob.so.1 /usr/lib/libcob.so.1
popd
echo 'alias cobc="$HOME/.cobol/gnu-cobol-1.1/cobc/cobc $@"' >> "$HOME/.bash_aliases"
```

